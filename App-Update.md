# In-app update check and APK install

Ledgerly is distributed outside Google Play as release-signed, split per-ABI APKs attached to GitHub Releases. The app checks for a newer release once per launch, shows a "new version" pill beside the app version in Settings (plus a dot on the Settings nav icon), and — when the user taps the pill — downloads the APK for this device's ABI, verifies its SHA-256, and installs it through a `PackageInstaller` session. Anything that prevents the verified in-app path falls back to opening the APK URL in the system browser.

The feature spans four Dart layers plus two Kotlin files: `AppReleaseService` (GitHub JSON and the download), `ApkInstallerService` (the channel wrapper), `AppUpdateRepository` (ABI selection, semver, checksum, cache and outcome mapping), `AppUpdateController` (the tap-driven state machine), and `MainActivity` + `InstallStatusReceiver` on the Android side. The full design rationale, including the rejected alternatives (`ota_update`, `flutter_app_update`, an `ACTION_VIEW` + FileProvider route), is recorded in `docs/solutions/architecture-patterns/android-in-app-apk-self-update-packageinstaller-session.md`.

## The launch gate

The check runs automatically at most once per launch, and only on Android ABIs.

- `App` schedules it from the first-frame callback, alongside the recurring-generation kick-off and `backUpIfDue`, and passes it `exchangeRateRepository.startupRefresh` as the future to wait on. The ordering (first frame, then the startup FX refresh, then exactly one release check) is pinned by `test/widget/app/app_update_check_test.dart`, which fails if something starts `defaultCurrencyProvider` early enough to starve the refresh.
- `AvailableAppUpdate.checkAfter(ready)` sets a private `_requested` flag before doing any work, so concurrent and later calls are no-ops. Its `build()` is side-effect free and returns `null` until the check resolves.
- If `AppUpdateRepository.isSupported` is false — any ABI other than `androidArm64`, `androidArm`, `androidX64` — it returns immediately without awaiting the refresh or starting a timer, so non-Android platforms pay nothing. `AppUpdateRepository.findUpdate` repeats the same guard, which is why a test asserts the service and the installed-version reader are never called off Android.
- The wait on `ready` is capped by a 30-second timeout whose `onTimeout` swallows, so an FX refresh that never settles cannot cancel the check.
- A failure of any kind (`DioException`, but also `Error`s such as a throwing `PackageInfo` read) is caught and logged as the exception *type* only — `AvailableAppUpdate.checkAfter failed (${e.runtimeType})` — and never rethrown to the unawaited caller. The repository's own debug lines follow the same type-only convention, which the repo enforces because release-build logs must not carry exception messages.

A failed restore restart reruns the check without any extra wiring: `bootstrapFor`'s `appRestart` override launches a fresh `ProviderScope` and a new `App`, so the keep-alive `AvailableAppUpdate` is rebuilt with `_requested == false` and the first-frame callback fires again. That is the "once per launch, and once more after a restore restart" behaviour in practice; see [Bootstrap and routing](Bootstrap-and-Routing).

## Finding the update

`AppReleaseService.fetchLatestRelease` issues a fixed, unauthenticated `GET https://api.github.com/repos/BigtoC/ledgerly/releases/latest` with `Accept: application/vnd.github+json` on the shared Dio client. It parses defensively into records rather than models — the `services_forbid_upstream_and_siblings` import rule keeps `lib/data/services/` out of `domain/models/` (see [Layer boundaries](Layer-Boundaries)). Entry points without a string `name` and `browser_download_url` are skipped; `digest` and `size` become `null` when absent or of the wrong JSON type; a body without the expected shape yields `null`.

`AppUpdateRepository.findUpdate` then applies four filters in order:

1. **Version.** `isNewerVersion(tagName, installedVersion)` is a strict `x.y.z` comparison with an optional leading `v`, run on the installed version read from `PackageInfoService` through the injected `installedVersion` callback. A tag that does not parse — `v0.8.0-rc1`, for instance — counts as *not* newer.
2. **Asset name.** Only `ledgerly-<tag>-<abi-suffix>.apk` matches, with the suffix taken from the ABI map (`arm64-v8a`, `armeabi-v7a`, `x86_64`). `android-release.yml` builds with `--split-per-abi` and renames each output to exactly that pattern, so the name is the contract between CI and the client; the release's `-checksums.txt` asset is ignored in favour of GitHub's own per-asset `digest`.
3. **Scheme.** The `browser_download_url` must parse and be `https`.
4. **Digest form.** The asset `digest` must match `^sha256:([0-9a-fA-F]{64})$` **and** `size` must be present. Only then are `sha256` (lowercased hex) and `sizeBytes` set on the `AppUpdate`; otherwise both stay `null`.

A failed check rethrows instead of returning `null`. That distinction is deliberate: the caller prunes the cache directory after a `null` result, and a network error that looked like "up to date" would delete a verified APK.

## The cache directory and the prune rule

Downloads live in `<temporary directory>/updates` (`AppReleaseService.updatesDirectory`, created on demand), and downloads stream to `<name>.part` before being renamed into place.

**A successful check deletes stale APKs; a failed check deletes nothing.** `cleanUp(keep:)` deletes every entry in the updates directory whose name is not `keep?.fileName` — partial downloads, older versions, and the APK left behind by an install that already happened. It is best effort and never throws. `checkAfter` calls it only after `findUpdate` returned normally, passing the update it found (or `null`, which empties the directory when the app is up to date). Because the `catch` returns before `cleanUp`, an offline launch leaves a previously verified APK intact — the Android 11 case, where flipping "Install unknown apps" kills the app and the next tap must reuse the file already on disk.

## The in-app install path

The download path is **foreground only and tap-driven**. There is no background service, no WorkManager job, no notification, and no automatic download when the check finds an update: `AppUpdateController.start` is reached exclusively from the pill's `onPressed`. `AppUpdateController` is `keepAlive` (and not a family) so an in-progress download survives leaving the Settings screen, and progress is emitted only when the whole-percent value changes.

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Badge as NewVersionBadge
    participant Ctrl as AppUpdateController
    participant Repo as AppUpdateRepository
    participant GH as GitHub release assets
    participant Kotlin as MainActivity and InstallStatusReceiver

    User->>Badge: tap the new-version pill
    alt sha256 or size missing
        Badge->>GH: open APK URL in system browser
    else verified path available
        Badge->>User: confirm dialog with size in MB
        User->>Ctrl: start(update)
        Ctrl->>Repo: download(update, onProgress)
        alt verified file already in the updates directory
            Repo-->>Ctrl: reuse its path, no network
        else
            Repo->>GH: GET asset to name.part
            Repo->>Repo: compute SHA-256
            alt digest mismatch
                Repo->>Repo: delete the part file
                Repo-->>Ctrl: UpdateChecksumException
            else digest matches
                Repo-->>Ctrl: rename to name.apk and return path
            end
        end
        Ctrl->>Repo: canInstall()
        alt not allowed
            Ctrl->>Repo: openInstallSettings()
            Note over Ctrl: state ready with needsPermission
        else allowed
            Ctrl->>Repo: install(path)
            Repo->>Kotlin: channel install with path
            Kotlin->>Kotlin: stream APK into a session off the main thread
            Kotlin->>Kotlin: commit on the main thread
            Kotlin-->>Repo: PackageInstaller status code, or the process is replaced
            Repo-->>Ctrl: InstallOutcome
        end
    end
```

Caption: the tap-driven download, verification and install path, including the reuse shortcut.

### Download and verification

`AppUpdateRepository.download` requires `update.sha256` (the badge guarantees it is non-null before calling). It first looks for `<updates>/<fileName>` and returns it unchanged when its SHA-256 already matches, so a retry after a permission grant or a killed process costs no network. Otherwise it downloads to `<name>.part`, hashes the file with `crypto`'s `sha256.bind(file.openRead())`, and on mismatch **deletes the part file and throws `UpdateChecksumException`** — an APK that fails the digest check is rejected and never renamed into place or handed to the installer. Only on a match is the part file renamed and its path returned.

Errors are typed for the controller: `UpdateChecksumException`, `UpdateStorageException`, `UpdateDownloadException`. Two mappings matter. A `FileSystemException` — or a `DioException` whose `error` is a `FileSystemException`, which is how dio reports a full disk while writing received bytes — becomes `UpdateStorageException`, not a network error. Everything else from Dio, and any other throwable, becomes `UpdateDownloadException`. Dio's `deleteOnError: true` removes the partial file on transport failures.

### The `ledgerly/apk_installer` channel

`ApkInstallerService` is a `const` wrapper over `MethodChannel('ledgerly/apk_installer')` with three methods:

| Method | Return | Purpose |
| --- | --- | --- |
| `canRequestInstalls` | `bool`, `false` when the channel returns null | Whether "Install unknown apps" is granted; the Kotlin side answers `true` below API 26 and `packageManager.canRequestPackageInstalls()` above |
| `openInstallSettings` | `void` | Starts `Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES` with `package:<id>` on API 26+ |
| `install` | `int`, defaulting to `1` on a null result | Streams the file into a `PackageInstaller` session and returns the final `PackageInstaller.STATUS_*` code |

The Kotlin side (`android/app/src/main/kotlin/com/example/ledgerly/MainActivity.kt`, `InstallStatusReceiver.kt`) does the work:

- The copy and `fsync` run on a background `Thread`, because since Flutter 3.29 the Android platform thread and the UI thread are the same thread and blocking I/O in a channel handler would freeze the UI. `commit` is posted back with `runOnUiThread`, where the receiver also runs, so the pending `MethodChannel.Result` is registered before any status can arrive.
- Session params set the package name and size, plus `setRequireUserAction(USER_ACTION_NOT_REQUIRED)` on API 31+ so a self-update needs no confirm dialog. The commit intent is an *explicit* intent to `InstallStatusReceiver` (required for mutable `PendingIntent`s on target 34+) wrapped in a flag that is `FLAG_MUTABLE` on API 31+.
- `STATUS_PENDING_USER_ACTION` is still handled: the receiver starts the `EXTRA_INTENT` confirm activity and returns, and the final status arrives later. The typed `getParcelableExtra` overload is used only on API 34+, because it is buggy on API 33.
- A superseded install is handled on both sides. A newer tap abandons the in-flight session and completes the older `Result` with `STATUS_FAILURE_ABORTED`; the receiver drops any status whose `EXTRA_SESSION_ID` no longer matches `pendingSessionId`, so that late ABORTED cannot masquerade as a user cancel. On success Android replaces the process, so **the Dart `install` future usually never completes** — no UI should wait for it.

### `InstallOutcome` and the status map

`AppUpdateRepository.install` translates the raw status code and never throws:

| `PackageInstaller` status | `InstallOutcome` | Meaning in the UI |
| --- | --- | --- |
| `0` (`STATUS_SUCCESS`) | `success` | The process is being replaced; the controller leaves the state at "installing" |
| `3` (`STATUS_FAILURE_ABORTED`) | `cancelled` | Back to "install", so the tap can be repeated |
| `5` (`STATUS_FAILURE_CONFLICT`) | `signatureConflict` | Typically a debug build signed with a different key |
| `6` (`STATUS_FAILURE_STORAGE`) | `storage` | Out of space; the Kotlin side also maps `IOException` here |
| anything else, plus a `PlatformException` from the channel | `failed` | Generic failure |

### Controller state machine

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> downloading: tap and confirm
    failed --> downloading: tap and confirm again
    downloading --> downloading: progress percent changes
    downloading --> failed: checksum, storage or network
    downloading --> ready: downloaded, permission not granted
    downloading --> installing: downloaded, permission granted
    ready --> installing: tap again, no re-download
    installing --> installing: a newer tap replaces this one
    installing --> ready: cancelled
    installing --> failed: signature conflict, storage or other failure
```

Caption: `AppUpdateState` transitions driven by the pill's taps and the install outcome.

`AppUpdateController.start` ignores taps while `AppUpdateDownloading` and forwards taps while `AppUpdateReady` or `AppUpdateInstalling` straight to `_install` with the cached path — re-tapping an installing session is deliberate, since Android 10+ can block the confirm activity from the background and a re-tap relaunches it. `_install` bumps an attempt counter and routes every result through `stale() => !ref.mounted || attempt != _installAttempt`, so a superseded call leaves the state alone. A throwing `canInstall()` or `openInstallSettings()` moves to `failed(generic)` rather than stranding the machine, and every `await` is followed by a `ref.mounted` check.

## Browser fallback

The in-app path **fails closed**: the pill only starts a download when `AppUpdate` carries both `sha256` and `sizeBytes`. A release whose asset has no digest, a non-`sha256:` digest, a short hex string, or no `size` produces an update with both fields `null`, and the pill opens `apkUrl` in the system browser instead of downloading anything. That is why `findUpdate` demands both fields together rather than using whichever is available.

Every failed state also offers the same escape. The failure SnackBar (`network`, `checksum`, `storage`, `signatureConflict`, `generic`) carries an "Open in browser" `SnackBarAction`, and the permission-needed SnackBar explains the setting without it. Opening uses `openInSystemBrowser`, which calls `launchUrl` with `LaunchMode.externalApplication` and converts url_launcher's `PlatformException` (thrown when no browser resolves) into `false`; a `false` result shows a "could not open the download link" SnackBar. The launcher is injected through the widget's `launch` parameter so widget tests can observe the exact `(uri, mode)` pair. The manifest declares `VIEW` queries for `https` and `http` so a system browser resolves.

## Android manifest and permissions

`android/app/src/main/AndroidManifest.xml` adds `REQUEST_INSTALL_PACKAGES` (needed to install an APK on target 26+) and `UPDATE_PACKAGES_WITHOUT_USER_ACTION` (the normal permission behind the prompt-free Android 12+ self-update), and declares `.InstallStatusReceiver` with `android:exported="false"` so only the system and the app's own `PendingIntent` can deliver a session status.

The Kotlin behaviour behind those declarations cannot be unit-tested here: there is no Kotlin test harness, so `MainActivity`'s channel handler, the background copy, the commit race and the receiver's session filtering are **verified by hand on a device**, not by tests. `docs/superpowers/plans/2026-10-30-in-app-apk-update.md` (Task 10) holds the checklist used before merge: prompt-free install on Android 14/15, the Android 11 process kill on granting the toggle with reuse of the verified file afterwards, cancelling the confirm dialog, a `CONFLICT` against a debug build, and airplane mode mid-download. `flutter build apk --debug` is the only compile-time check on the Kotlin.

What *is* automated is a shallow textual guard: `test/unit/app/android_in_app_update_manifest_test.dart` reads the manifest and `MainActivity.kt` as text and asserts both permissions, the non-exported receiver, and that the channel name in Kotlin matches the one `ApkInstallerService` uses. The Dart side is covered by `test/unit/repositories/app_update_repository_test.dart` (ABI selection, digest parsing, semver, the `.part`/rename flow, file reuse, the status map, cleanup), `test/unit/providers/available_app_update_provider_test.dart` (ordering, once-only, 30 s timeout, cleanup on success only, no escaping errors), `test/unit/controllers/app_update_controller_test.dart` (tap while downloading, re-tap mid-install, throwing native helpers, progress throttling) and `test/widget/features/settings/new_version_badge_test.dart` (browser fallback, the confirm dialog, the failure SnackBars).

## Extension points and constraints

- **A new distribution channel or release host** means changing `AppReleaseService`, not the repository: the ABI-to-asset mapping, semver rule, scheme check and digest rule all live in `AppUpdateRepository` and are host-agnostic.
- **`appUpdateRepositoryProvider` lives in `lib/app/providers/repository_providers.dart`, not next to `availableAppUpdateProvider`.** Widgets import `app_update_provider.dart` for the update value; keeping the repository provider elsewhere stops them reaching the repository, which the import rules otherwise forbid in `lib/ui/`. `appVersionProvider` follows the same reasoning.
- **The repository is constructed with all of its environment injected** (`_installer`, `_updatesDir`, `_installedVersion`, `_abi`), which is what makes the whole check-and-install path testable without platform channels, and the shared Dio client supplies the 10-second timeouts.
- **The first release that ships the in-app installer still has to be installed through the browser**, and Android's same-signing-key rule remains the actual trust anchor for authenticity — the digest check guarantees the bytes match what the release published, not that the release is trustworthy.
- The in-app flow is the only consumer; nothing else in the app tracks a download or an install in progress, and the `updates` directory is the entire on-disk state.


<details>
<summary>Sources (25 files at <code>a32e7f4</code>)</summary>

- [`.github/workflows/android-release.yml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/.github/workflows/android-release.yml)
- [`android/app/src/main/AndroidManifest.xml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/android/app/src/main/AndroidManifest.xml)
- [`android/app/src/main/kotlin/com/example/ledgerly/InstallStatusReceiver.kt`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/android/app/src/main/kotlin/com/example/ledgerly/InstallStatusReceiver.kt)
- [`android/app/src/main/kotlin/com/example/ledgerly/MainActivity.kt`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/android/app/src/main/kotlin/com/example/ledgerly/MainActivity.kt)
- [`docs/superpowers/plans/2026-10-30-in-app-apk-update.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/superpowers/plans/2026-10-30-in-app-apk-update.md)
- [`lib/app/app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/app.dart)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/providers/app_restart_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_restart_provider.dart)
- [`lib/app/providers/app_update_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_update_provider.dart)
- [`lib/app/providers/app_version_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_version_provider.dart)
- [`lib/app/providers/repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)
- [`lib/core/utils/system_browser.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/system_browser.dart)
- [`lib/data/repositories/app_update_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/app_update_repository.dart)
- [`lib/data/services/apk_installer_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/apk_installer_service.dart)
- [`lib/data/services/app_release_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/app_release_service.dart)
- [`lib/domain/models/app_update.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/models/app_update.dart)
- [`lib/ui/features/settings/view_models/app_update_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/app_update_controller.dart)
- [`lib/ui/features/settings/view_models/app_update_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/app_update_state.dart)
- [`lib/ui/features/settings/views/new_version_badge.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/new_version_badge.dart)
- [`test/unit/app/android_in_app_update_manifest_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/android_in_app_update_manifest_test.dart)
- [`test/unit/controllers/app_update_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/app_update_controller_test.dart)
- [`test/unit/providers/available_app_update_provider_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/providers/available_app_update_provider_test.dart)
- [`test/unit/repositories/app_update_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/app_update_repository_test.dart)
- [`test/widget/app/app_update_check_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/app/app_update_check_test.dart)
- [`test/widget/features/settings/new_version_badge_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/settings/new_version_badge_test.dart)

</details>

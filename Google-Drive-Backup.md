# Google Drive backup and restore

Ledgerly can copy its whole SQLite database into the connected Google account's hidden Drive `appDataFolder` and restore it later, on this device or on another. The feature is opt-in and off by default, keeps exactly one Drive file per device, stores no server, encrypts nothing (the Backup screen says so), and adds no schema change: a backup is a `VACUUM INTO` snapshot of the live database, so its `user_version` already equals the `schemaVersion` of the app that wrote it.

| Piece | Responsibility |
| --- | --- |
| `lib/data/services/google_auth_service.dart` | The `drive.appdata` grant, silent tokens, sign-out. No HTTP. |
| `lib/data/services/google_drive_service.dart` | Drive v3 REST over the shared `Dio`: account email, list, resumable upload, download, delete. |
| `lib/data/repositories/backup_repository.dart` | All orchestration: due check, account check, upload + prune, restore staging, connect offer, disconnect, delete. Throws `BackupException(BackupFailure)`. |
| `lib/data/services/database_file_service.dart` | The only owner of the database's file paths, including the staged restore and the `.old` pair. |
| `lib/ui/features/settings/backup/view_models/backup_controller.dart` | Keep-alive controller with `idle` / `working(job)` / `failed(failure)` and the single "already requested" guard. |
| `lib/app/bootstrap.dart` + `app_restart_provider.dart` | The file swap, the confirmation, the rollback and the only in-process restart in the app. |

Nothing in this slice logs an email, a path or backup data: `BackupRepository` logs nothing, and `BackupController` logs only an exception's `runtimeType`. Failure messages are localized (`backupFailed*`, `backupRestoreFailedSnackbar`) and surfaced by the screen.

## The `drive.appdata` grant and the account check

`GoogleAuthService` wraps `google_sign_in` 7.x and asks for exactly one scope, `https://www.googleapis.com/auth/drive.appdata`. Its constructor is side-effect free: `initialize(serverClientId: <Web client id>)` runs lazily on first use, memoized per `GoogleSignIn` object in a static `Expando`. That memo matters because the restore restart builds a **new** service object over the same process-wide `GoogleSignIn.instance`, and `initialize` must run exactly once per process. The Web client id is Android's Credential Manager `serverClientId`; OAuth client ids for installed apps are not secrets and no client secret is ever used.

- `connect()` — user tap only: `authenticate(scopeHint:)` then `authorizeClient.authorizeScopes(...)`, returning the picked email. A `GoogleSignInException` with code `canceled` returns `null`; anything else rethrows.
- `accessToken()` — `authorizationForScopes(...)`, returning `null` when there is no grant. It names no account.
- `clearToken(token)` — drops a token from the SDK cache after a 401.
- `signOut()` — `GoogleSignIn.signOut()` only; never `disconnect()`, so no revoke.

Because a silent token does not name an account, every command in `BackupRepository` that needs Drive goes through `_token()` (the "account check"): the stored `backup_account_email` must be non-null, `accessToken()` must be non-null, and Drive `about.get`'s `user.emailAddress` must equal the stored email ignoring letter case. Anything else throws `BackupException(BackupFailure.notAuthorized)`, which the screen renders as a Reconnect prompt. A null stored email short-circuits before any plugin call, so a device that is not connected never reaches `google_sign_in` from this path either. Token fetch and the subsequent listing run one after the other, never concurrently, so a list can never run against another account's token.

`GoogleDriveService` puts the token on each request as an `Authorization: Bearer` header via per-call `Options` — never as an `access_token` query parameter and never in an interceptor, because the shared `Dio` also carries the exchange-rate and GitHub-release requests. It returns records rather than models, since the service layer may not import `domain/` or repositories (see [Layer boundaries](Layer-Boundaries)). Details that shape behaviour:

- `list` pages through `appDataFolder` following `nextPageToken` (a page may hold fewer than `pageSize` files even when more exist), parses `size` from Drive's int64-as-string form, skips entries without an id or a numeric size, and treats a missing `appProperties` map as empty.
- `upload` is a resumable session: a `POST` with the metadata (`name: ledgerly.sqlite`, `parents: ['appDataFolder']`, the `appProperties`, `X-Upload-Content-Type: application/vnd.sqlite3`) and then one `PUT` of the file stream to the session's `Location`. Send timeout is `60 s + length ~/ 16384` so a stalled uplink fails instead of hanging; the 60 s receive bound also times the wait for Drive's answer after the last byte. A timeout there can drop a file Drive has stored, which the next backup then reads as a clone. If the `PUT` resource carries no `size`, a `files.get` reads it; a missing id and size is a `FormatException`.
- `delete` treats 404 as success (the file is already gone). `appDataFolder` files cannot be trashed, so every delete is permanent.
- `download` uses `alt=media` with `deleteOnError: true`.

`_mapDio` is the single failure mapper. Connection timeouts, send/receive timeouts and connection errors — plus a raw `SocketException` or `HttpException` that dio wraps with type `unknown` when a transfer is cut off mid-flight — become `noNetwork`. A 401 first calls `auth.clearToken(token)` so the next attempt gets a fresh token, then becomes `notAuthorized`. A 403 whose `errors[].reason` is `storageQuotaExceeded` becomes `storageFull`. Every other status is rethrown and reported by the controller as `unknown`.

## When a backup is due

`BackupRepository.isDue()` reads preferences only and therefore cannot touch the plugin: a null `backup_account_email` returns `false`, `BackupFrequency.off` returns `false`, and only then are `last_backup_at` and the clock consulted. The periods are 20 hours for Daily and 6 days 20 hours for Weekly — a 4-hour slack that keeps someone who opens the app at roughly the same time each day on a daily backup. A `last_backup_at` in the future (the clock was ahead and was corrected) counts as due, as does a missing one.

`BackupController.backUpIfDue({required after})` is the automatic entry point and encodes the rest of the policy:

- While the state is `BackupWorking` — or when `_isDue()` is false — it returns **before** awaiting anything, so no timer starts and no plugin is called. `_isDue` also returns false when the container is disposed or the check throws.
- Otherwise it awaits the startup FX refresh (`after`, capped at 30 s with the timeout swallowed), checks due again — a tap, another trigger's backup, Disconnect or Off may have finished during the wait — and then calls `backUpNow()`.
- It never throws, because `App` calls it unawaited.

`App` calls it from its post-frame callback and from `AppLifecycleListener(onShow:)` (coming back from the background), deliberately not from `onResume`, which also fires for the notification shade and the Connect account picker. Writing `last_backup_at` starts nothing: the Settings tile only *watches* it for its overdue subtitle. See [Bootstrap sequence, first frame and routing](Bootstrap-and-Routing) for the first-frame ordering and [Settings and splash](Settings-and-Splash) for the tile.

## Backup: snapshot, upload, prune

`BackupRepository.backUp()` is the whole upload path. The ordering is the design: fail before writing a snapshot, decide identity before pruning, and record success before deleting the previous file.

```mermaid
flowchart TD
    A["backUp() called"] --> B["_token: stored email, silent token, about.get email compare"]
    B -->|"missing or other account"| F1["BackupException notAuthorized"]
    B --> C["list appDataFolder before the snapshot"]
    C --> D["stored device_id or a new UUID"]
    D --> E{"same-id file at pending_backup_at?"}
    E -->|"newer than last_backup_at, or no last_backup_at"| E1["setLastBackupAt(pending_backup_at)"]
    E -->|"no"| G
    E1 --> G{"same-id file newer than last_backup_at, or no last_backup_at?"}
    G -->|"yes, cloned install"| G1["take a new device_id before pruning"]
    G -->|"no"| H
    G1 --> H["snapshotFile deletes any leftover snapshot"]
    H --> I["VACUUM INTO the cache snapshot under exclusively"]
    I --> J{"attached quick_check ok and user_version equals schemaVersion?"}
    J -->|"no"| F2["BackupException corrupt"]
    J -->|"yes"| K["one clock read, setPendingBackupAt(now), upload with five appProperties"]
    K --> L{"uploaded size equals snapshot length?"}
    L -->|"no"| L1["delete the new file by id, then corrupt"]
    L -->|"yes"| M["setLastBackupAt(now), clear pending_backup_at"]
    M --> N["delete every listed file whose device_id is this device's"]
    N --> O["finally: delete the snapshot"]
```

1. **Account check, then device id** — `_token()` throws `notAuthorized` before any Drive call or snapshot write; the id is the stored `device_id` or a fresh UUID v4 written through `setDeviceId`.
2. **List first** — `_drive.list` runs *before* `VACUUM INTO`, so an offline attempt fails fast without writing a snapshot file.
3. **Identity reconciliation** — described in the next section.
4. **Snapshot** — `snapshotFile()` returns `<cache>/ledgerly-backup.sqlite` with any leftover already deleted, because `VACUUM INTO` refuses an existing file. The snapshot is written with `_db.exclusively(() => _db.customStatement('VACUUM INTO ?', [path]))`; `exclusively` takes the connection without a transaction, which `VACUUM INTO` needs.
5. **Snapshot check** — `_attached(snapshot.path, _check)` must return exactly `_db.schemaVersion`, otherwise `corrupt`. The same helper is used for restores: it runs `quick_check` and reads `user_version`, rejecting a non-`ok` row or a version below 1 (Drift would treat such a file as new and run `onCreate` over its tables).
6. **Upload** — one `now = _clock()` read feeds `created_at`, `pending_backup_at` and the later `last_backup_at`; three different times would let the clone check below mistake this device's own file for another install's. The five `appProperties` are `schema_version`, `app_version`, `created_at`, `platform`, `device_id` — never anything from the ledger. `setPendingBackupAt(now)` is written before the upload, so a lost response is recognisable later.
7. **Size check** — a mismatch deletes the file just created (by id, so nothing else goes) and throws `corrupt`.
8. **Record, then prune** — `setLastBackupAt(now)` and `setPendingBackupAt(null)` come *before* pruning, so a process killed mid-prune leaves no own file newer than `last_backup_at`. Pruning deletes every file from the earlier listing whose `appProperties['device_id']` equals this device's id; other devices' files and untagged files are never touched.
9. **Cleanup** — the snapshot is deleted in a `finally`.

If any step fails, the device's previous backup stays in Drive and `last_backup_at` is unchanged. Pruning matches on the raw `device_id` property rather than on the parsed entry, so a file without that property is never deleted, and a file that carries this device's id is deleted even when its other properties are unparseable — those files are invisible to the listing and to the clone check, not to the prune.

## Device identity: the clone rule and lost responses

A `device_id` is a UUID v4 in `user_preferences`, and a Drive file's `appProperties['device_id']` names the device that wrote it. Two rules keep this consistent:

- **A same-id file newer than this device's last backup implies a cloned install.** `own` is the set of `created_at` values of listed files carrying this device's id. This device's own files have `created_at` exactly equal to `last_backup_at` (both come from the one `now`) or, after a restore, before it. So any own file strictly newer than `last_backup_at` — or *any* own file when `last_backup_at` is null, which can only happen when an install copied `ledgerly.sqlite` through Android Auto Backup, iOS device transfer or a reinstall and already holds an id from a failed offline first attempt — was written by another install sharing the id. The repository then takes a new UUID **before** the upload, so the prune step deletes nothing of the other install's.
- **`pending_backup_at` reconciles an upload whose response was lost.** Before the clone rule runs, if `pending_backup_at` is set, some own file has exactly that `created_at`, and it is newer than `last_backup_at` (or there is none), that file is this device's own upload whose response never arrived. It is promoted with `setLastBackupAt(pending_backup_at)` — only forward, so a clock that went back cannot turn another install's file into an own one — and the clone rule then finds nothing newer. Without this, every lost response would look like a clone and each retry would leak a file into Drive.

Both rules are pinned in `test/unit/repositories/backup_repository_test.dart` (`clone check` group), including a second consecutive lost response and the clock-went-back case. The restore side of identity — a backup from another device forces a new id — is in [Restore](#restore-stage-swap-restart-roll-back).

## Listing, the connect offer, disconnect and delete

`account()` returns `(email, backups)` newest first, or `null` when no email is stored — with no plugin call. `_backups` keeps a listed file only when all five `appProperties` keys are present as strings and both `schema_version` and `created_at` parse; each surviving entry carries `isThisDevice` (`device_id` equals this device's stored id) and `restorable` (`schema_version <= _db.schemaVersion`). The list is sorted by `created_at` descending. A backup from a newer app is therefore shown but without a Restore action, and a file whose `schema_version` is beyond this app's is still *parsed*, so the clone rule and pruning still apply to it.

`connect()` is the Connect/Reconnect tap: `auth.connect()` (returns `null` if the picker was cancelled, in which case nothing is written and no Drive call is made), then the email is stored **before** the listing so the account check can pass. It returns the newest backup as a restore offer only when that backup is `restorable` and was created after this device's `last_backup_at`; a device with no `last_backup_at` is offered it only while its `transactions` table is empty, because it has no backup of its own to roll back to. A non-restorable newest backup gives no offer even when an older one is restorable. The offer is a UI dialog on the Backup screen; the same `stageRestore` path runs whichever way a restore was requested.

`disconnect()` is local only: it clears `backup_account_email` and sets `backup_frequency` to `off` **first** — `signOut()` can throw a `PlatformException` on Android, and once the email is null nothing calls the plugin silently — then calls `signOut()`. No token request, no Drive call and no revoke, so other devices on the same account keep backing up and the backups stay in Drive.

`delete(b)` runs the account check and calls `files.delete`; `appDataFolder` files cannot be trashed, so the deletion is permanent.

On the controller side every command goes through `_run`, which returns without writing while the state is `BackupWorking`, maps a `BackupException` to its `BackupFailure` and anything else to `unknown`, then writes the resulting state and invalidates the read-only `backupAccountProvider` so the screen re-reads Drive. `setFrequency` writes the preference directly with the same guard. The screen is a pure projection of the controller state, the account provider and the frequency stream; `PopScope` blocks back only while a restore is running, and a command confirmed in a dialog is skipped with a "backup is running" SnackBar if an automatic backup started while the dialog was open — so a queued Restore can never restart the app after the user has left the screen.

## Restore: stage, swap, restart, roll back

A restore never changes Drive and never writes to the open database. It downloads to a file beside the database, checks it, rewrites its device-identity rows, migrates it if it is older, stages it as `ledgerly.sqlite.restore`, and then restarts the app in process so bootstrap can swap the file in. The swap, the confirmation and the rollback are documented from the bootstrap side in [Bootstrap sequence, first frame and routing](Bootstrap-and-Routing); the Drive-side staging is below.

### Staging (`BackupRepository.stageRestore`)

- **Account check**, then **identity**: the staged file keeps this device's `device_id` only when the backup's `appProperties['device_id']` equals this device's id; a backup from another device, or a device with no id, gets a new UUID. The new id is bound into the staged file only, never written to the open database, so a failed restore leaves this device's identity alone and the next backup cannot prune the other device's file.
- **Download target**: `restoreDownloadFile()` returns `<documents>/ledgerly.sqlite.restore.part` after deleting any leftover `.part` *and* its `-journal` — a stale hot journal would otherwise be rolled into the fresh download the moment the file is attached. The download itself uses `alt=media` with `deleteOnError: true`.
- **Check and rewrite through the open connection**: `_attached(part.path, ...)` runs under `_db.exclusively`, attaching the download as `staged` so no second Drift instance can run migrations on a file that might be newer. Inside it, `_check()` runs `PRAGMA staged.quick_check` and reads `PRAGMA staged.user_version`; a version above `_db.schemaVersion` throws `newerSchema` (Drift's `onUpgrade` also runs on a downgrade, so a newer file must never be opened), and a non-`ok` check or a version below 1 throws `corrupt`. Any exception other than a `BackupException` out of `_attached` — SQLite rejects a non-database or truncated file at `ATTACH` — becomes `corrupt`.
- **Preferences surgery**, in three statements on the attached file: delete rows `device_id`, `backup_account_email`, `last_backup_at`, `pending_backup_at`, and `backup_frequency` only when this device has one; copy this device's `backup_account_email` and, when it exists, its `backup_frequency` from `main`; insert `device_id` (the resolved id) and `last_backup_at` (the restore time). The bound values are `jsonEncode`d exactly as `setDeviceId` and `setLastBackupAt` write them, and the `INSERT … SELECT` copies raw JSON rows. Consequences: the connection belongs to the device, so a restore never re-points it at another account; a device that never chose a frequency keeps the backup's, so a new phone stays on the old phone's Daily; `pending_backup_at` is dropped; and `last_backup_at` at the restore time means no automatic backup runs for one period and this device's pre-restore backup is not pruned immediately.
- **Open and migrate before staging**: the `.part` is opened once as `AppDatabase(NativeDatabase.createInBackground(part))`. When its version is below the current `schemaVersion` that open migrates it, `PRAGMA quick_check` is run again and must be `ok`. Then the six preferences bootstrap reads before its first frame (`theme_mode`, `locale`, `splash_enabled`, `splash_start_date`, `first_run_completed`, `default_currency`) are decoded through `DriftUserPreferencesRepository`. A `PreferenceDecodeException` becomes `newerSchema` — the realistic case is a theme value only a newer Ledgerly writes at the same schema version — so a bad backup fails on the Backup screen while the old database is still open instead of producing a blank app after the swap. The second instance is closed in a `finally`.
- **Stage**: `_files.stageRestore()` renames the `.part` to `ledgerly.sqlite.restore`. A `finally` in `stageRestore` calls `restoreDownloadFile()` again, which deletes the `.part` and its journal if a failure left them (after a successful staging the `.part` no longer exists).

### Across the restart

`BackupController.restore(b)` reads `appRestartProvider` before its first `await`, because the restart disposes the controller's container, then runs `_run(BackupJob.restore, ...)` around `stageRestore` followed by `await restart()`. `appRestartProvider`'s own body throws `UnimplementedError`; only `bootstrapFor` overrides it, which is what makes this the **only** feature that restarts the app in process.

```mermaid
sequenceDiagram
    participant Screen as Backup screen
    participant BC as BackupController
    participant Repo as BackupRepository
    participant Files as DatabaseFileService
    participant Restart as appRestart override
    participant Boot as bootstrapFor start

    Screen->>BC: restore(chosen backup)
    BC->>BC: read appRestartProvider before the first await
    BC->>Repo: stageRestore(backup)
    Repo->>Repo: _token account check, else notAuthorized
    Repo->>Files: restoreDownloadFile deletes leftover part and journal
    Repo->>Repo: download to ledgerly.sqlite.restore.part
    Repo->>Repo: ATTACH as staged, quick_check, user_version
    Note over Repo: above schemaVersion is newerSchema, bad file is corrupt
    Repo->>Repo: rewrite staged device_id, account, frequency, last_backup_at
    Repo->>Repo: open with AppDatabase, migrate if older, read startup preferences
    Repo->>Files: stageRestore renames part to ledgerly.sqlite.restore
    BC->>Restart: await restart()
    Restart->>Restart: launch SizedBox.shrink for one frame
    Restart->>Restart: db.close after endOfFrame
    Restart->>Boot: await start()
    Boot->>Files: applyStagedRestore
    Files->>Files: journal to .old-journal, database to .old, restore to database
    Boot->>Boot: open AppDatabase, intl data, preferences, seed short-circuits
    Boot->>Files: deleteOldDatabase deletes .old-journal then .old
    Boot-->>Screen: new ProviderScope on the restored data
    alt a step throws before launch
        Boot->>Files: rollBackRestore moves .old-journal and .old back
        Files->>Files: delete restored file and its journal
        Boot->>Boot: start(restoreFailed: true)
        Boot-->>Screen: SnackBar over splash or Home
    end
```

The `SizedBox.shrink()` interim frame is load-bearing, not cosmetic: `runApp` with the new `ProviderScope` directly would let Flutter keep the old `ProviderScopeState` and only swap its overrides, so the splash snapshot would stay bound to the old preferences repository and the keep-alive controllers would keep their state. One blank frame unmounts the old scope, whose `dispose` disposes its container, before `db.close()` and `start()` run. The new `App`'s first frame then runs recurring generation, the update check and the automatic backup check again; the backup check finds nothing due because the restore wrote `last_backup_at`.

### The file swap and its rollback (`DatabaseFileService`)

`DatabaseFileService` owns every path and can be constructed `const` because its directory getters default to the `path_provider` tear-offs: `<documents>/ledgerly.sqlite` (the `drift_flutter` default, so no existing data moved), `.restore`, `.restore.part`, `.old`, `.old-journal` and `<cache>/ledgerly-backup.sqlite`.

`applyStagedRestore()` runs in bootstrap before the database is constructed, and moves a hot journal with its own database: `ledgerly.sqlite-journal` → `ledgerly.sqlite.old-journal` **first**, then `ledgerly.sqlite` → `ledgerly.sqlite.old`, then `ledgerly.sqlite.restore` → `ledgerly.sqlite`. A hot journal stays paired with its own database; SQLite would otherwise roll the old file's journal into the restored file on the first open and corrupt it. Every step is safe to repeat or skip after a process death, which is why the method covers four states: staged file present (do the swap), staged file and `.old` but no database (finish the rename), `.old` with no database and no `.restore` (an interrupted rollback, so finish it), and `.old` beside the database (an unconfirmed restore, left for bootstrap to confirm or roll back).

`rollBackRestore()` returns `false` and changes nothing when there is no `.old`. Otherwise it deletes the restored file's journal and the restored file, deletes any stray `.restore`, renames `.old-journal` back to `-journal` and `.old` back to the database, and returns `true`. It deletes the restored file's journal only while the restored file exists: once that file is gone, a `-journal` can only be the old file's, moved back by an interrupted rollback. The sequencing relies on POSIX `unlink` and `rename`, which work while Drift's isolate still holds the closed file.

`deleteOldDatabase()` confirms a restore after every pre-launch step has passed, deleting `.old-journal` before `.old` so a stale journal is never paired with a later restore's `.old`. `snapshotFile()` deletes a leftover snapshot before returning it, and `restoreDownloadFile()` deletes a leftover `.part` and its journal for the hot-journal reason above.

### The user-visible failure

If any step inside `start()` throws before `runApp`, bootstrap closes the database it opened and calls `rollBackRestore()`. When there is no `.old` — nothing was restored, or the old database is failing again after its own rollback — the call returns `false` and the error is rethrown, which is what bounds the rollback loop. Otherwise `start(restoreFailed: true)` runs the sequence again on the old database, and `App(restoreFailed: true)` shows the SnackBar "Restore failed. Your previous data was kept." (`backupRestoreFailedSnackbar`) on its first frame through the `GlobalKey<ScaffoldMessengerState>` handed to `MaterialApp.router`. That key is why the message appears over whichever screen opens first — splash or Home — rather than requiring the Backup screen to still be mounted. The guarded window ends at `runApp`: a failure while building the first frame is not rolled back, and on the in-process restart path a failure of the *old* database after a rollback leaves the blank interim frame. If the process dies mid-rollback, the next cold start's `applyStagedRestore()` finishes it quietly, without the message.

## Verification

- `test/unit/services/database_file_service_test.dart` — every state of `applyStagedRestore` (including a swap stopped between the journal rename and the database rename, and interrupted-rollback recovery), the journal-pairing cases of `rollBackRestore` and `deleteOldDatabase`, leftover cleanup for `snapshotFile` and `restoreDownloadFile`, and the `.part` → `.restore` rename.
- `test/unit/repositories/backup_repository_test.dart` — the bulk of the behaviour: `isDue` thresholds and clock-skew cases with `verifyZeroInteractions(auth)`, the account check (null token, another account's token, case-insensitive email) with no Drive call, listing/parsing and `restorable`, the upload ordering (`verifyInOrder` account email → list → upload → prune), the clone and lost-response groups, the `_mapDio` matrix (timeouts, mid-transfer `SocketException`/`HttpException`, 403 `storageQuotaExceeded`, 401 clearing the token, 429/500 rethrown), the size-mismatch delete, and the full restore round trip through `applyStagedRestore` including identity, frequency, `last_backup_at` and a v7 backup migrated before staging. A hot-journal case proves a leftover `.part-journal` cannot alter the staged rows.
- `test/unit/app/bootstrap_restart_test.dart` — drives the real `bootstrapFor` on a file database: staged restore opened and `.old` deleted before launch, a damaged restore rolled back with `restoreFailed: true`, rethrow when the old database also fails, the interim `SizedBox` frame, and a second restart closing the first database.
- `test/unit/controllers/backup_controller_test.dart`, `test/widget/app/backup_trigger_test.dart`, `test/widget/app/restore_failed_snack_bar_test.dart`, `test/widget/features/settings/backup_screen_test.dart`, `test/unit/l10n/cloud_backup_l10n_test.dart` — controller state machine and guards, the first-frame and `onShow` triggers (and no trigger on a bare resume), the SnackBar, the screen's bodies, and three-locale string parity.

Tests for the schema and the migration chain live on [Data model and schema](Data-Model-and-Schema); the general testing conventions are on [Test strategy](Test-Strategy).


<details>
<summary>Sources (13 files at <code>a32e7f4</code>)</summary>

- [`l10n/app_en.arb`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/l10n/app_en.arb)
- [`lib/app/app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/app.dart)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/providers/app_restart_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_restart_provider.dart)
- [`lib/app/providers/repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)
- [`lib/app/providers/service_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/service_providers.dart)
- [`lib/data/repositories/backup_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/backup_repository.dart)
- [`lib/data/repositories/user_preferences_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/user_preferences_repository.dart)
- [`lib/data/services/database_file_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/database_file_service.dart)
- [`lib/data/services/google_auth_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/google_auth_service.dart)
- [`lib/data/services/google_drive_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/google_drive_service.dart)
- [`lib/ui/features/settings/backup/view_models/backup_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/backup/view_models/backup_controller.dart)
- [`test/unit/repositories/backup_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/backup_repository_test.dart)

</details>

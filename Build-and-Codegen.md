# Build, code generation and dependency hygiene

Ledgerly commits every generated artifact. Nothing in the build regenerates code
silently on someone else's machine: the Drift `part` files, Freezed states,
Riverpod providers, `lib/l10n/`, the `drift_schemas/` snapshots and the Drift
migration-harness helpers all live in git. CI's Analyse job re-runs the generator
only to prove the committed copies are current; the release and iOS-nightly
workflows regenerate before they build instead. This page lists which command
produces what, when it has to run, and the dependency rules that ride along with
it.

## Which command produces what

| Source of truth | Command | Committed output |
|---|---|---|
| `@freezed`, `@riverpod`, `@DriftDatabase` / `@DataClassName`, `json_serializable` | `dart run build_runner build --delete-conflicting-outputs` | `*.g.dart` / `*.freezed.dart` beside the source, wired by `part` / `part of` |
| `l10n/*.arb` plus [l10n.yaml](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/l10n.yaml) | `flutter pub get` (the `flutter:` section sets `generate: true`) | `lib/l10n/app_localizations.dart`, `app_localizations_en.dart`, `app_localizations_zh.dart` |
| a `schemaVersion` bump in `lib/data/database/app_database.dart` | `dart run drift_dev schema dump lib/data/database/app_database.dart drift_schemas/` | `drift_schemas/drift_schema_v<N>.json` |
| the JSON snapshots in `drift_schemas/` | `dart run drift_dev schema generate drift_schemas/ test/unit/repositories/_harness/generated/` | `schema.dart` (`GeneratedHelper`) plus `schema_v<N>.dart` (`DatabaseAtV<N>`) |
| the `flutter_native_splash:` stanza in [pubspec.yaml](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/pubspec.yaml) | `dart run flutter_native_splash:create` | Android `android/app/src/main/res/drawable*/` and `values-v31/styles.xml`; `ios/Runner/Base.lproj/LaunchScreen.storyboard` |

During development, `dart run build_runner watch --delete-conflicting-outputs` is
the loop for the first row.

```mermaid
flowchart TD
    A["Edit a file with a generated part"] --> B["dart run build_runner build --delete-conflicting-outputs"]
    B --> C["Committed *.g.dart and *.freezed.dart"]
    D["Edit an ARB in l10n/"] --> E["flutter pub get with generate true"]
    E --> F["Committed lib/l10n/app_localizations*.dart"]
    G["Bump schemaVersion in app_database.dart"] --> H["drift_dev schema dump"]
    H --> I["Committed drift_schemas/drift_schema_vN.json"]
    I --> J["drift_dev schema generate"]
    J --> K["Committed migration harness helpers"]
    L["Change splash config or asset"] --> M["dart run flutter_native_splash:create"]
    M --> N["Committed Android res and iOS LaunchScreen"]
    C --> O["CI Analyse job: regenerate, then fail if git status changes"]
    F --> O
```

Every source edit has one generator and one committed artifact, and the CI
Analyse job is the gate that proves the artifact matches.

## `build_runner`: any edit, not only annotation changes

The rule is broader than it looks: **regenerate after any edit to a file that has
a generated part**, not only after an annotation changes ([AGENTS.md](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/AGENTS.md)).
`riverpod_generator` hashes the provider's source with comments excluded, so
renaming a method, changing a body or reordering parameters leaves the committed
`.g.dart` stale even though the annotation is untouched. Freezed and Drift parts
are no different.

A stale part does not fail compilation; it makes the runtime disagree with the
source. `keepAlive: true` present in source but absent from the generated
provider leaves the provider autoDispose, and the `dependencies` list that the
lint's runtime assertion reads exists only in the generated file, so an
un-regenerated edit still trips it at runtime (see
[State and providers](State-and-Providers)).

So the loop is: edit, run `dart run build_runner build --delete-conflicting-outputs`,
and commit the regenerated files **in the same commit** as the source change. The
Analyse job in [.github/workflows/check.yml](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/.github/workflows/check.yml)
runs `build_runner` right after `flutter pub get` and fails when
`git status --porcelain` is non-empty, so the check passes only when the committed
copies already match what the generator produces.

### Where CI enforces it

- **Analyse is the only gate.** `check.yml` says so in its own comment: the three
  jobs run in parallel, only `analyze` runs `build_runner` and diffs the result,
  and the `test` and `android-build` jobs build from the committed generated files
  as they are.
- **The ship pipelines regenerate without diffing.** `android-release.yml` runs
  `dart run build_runner build --delete-conflicting-outputs` before
  `flutter build apk --release --split-per-abi`, and `ios-nightly.yml` runs it
  before `flutter build ios --no-codesign --debug`. A stale part is therefore
  refreshed in the working tree of those builds; nothing there reports the drift,
  so the Analyse job is what keeps it out of `main`.
- **The workflow itself is path-filtered.** `check.yml` has the same
  `paths-ignore` list on `pull_request` and `push`: `docs/**`, `**/*.md`,
  `site/**`, `.github/scripts/**`, `.github/workflows/github-pages.yml` and
  `.github/workflows/site-check.yml`. A change confined to those paths skips the
  workflow, and with it the codegen gate, the format check, `dart analyze` and
  `tool/check_riverpod_lint.sh`.

## l10n is generated by `flutter pub get`

`flutter:` in [pubspec.yaml](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/pubspec.yaml) sets `generate: true`, so
`flutter pub get` runs `gen-l10n`. [l10n.yaml](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/l10n.yaml) points the sources
at `l10n/`, the template at `app_en.arb`, the output class at `AppLocalizations`
and the output directory at `lib/l10n`, with `nullable-getter: false`; callers
import `package:ledgerly/l10n/app_localizations.dart`. Nothing else has to be run
for translations to appear.

Because the Analyse job runs `flutter pub get` before it checks `git status`,
the same gate that catches a stale `.g.dart` also catches a stale `lib/l10n/`.

Two operational details:

- **`l10n/app_zh.arb` must never be deleted.** It is an intentional bare-fallback
  shim holding only `appTitle`. `flutter_localizations` fails codegen with
  `Arb file for a fallback, zh, does not exist` when only `app_zh_CN.arb` and
  `app_zh_TW.arb` are present, and bare `zh` resolves to English at runtime
  anyway.
- **`untranslated-messages-file: untranslated-messages.txt`** redirects the
  "NN untranslated message(s)" warning for every new key into a file that
  `.gitignore` excludes, so stdout stays quiet while the report remains readable.

Locale resolution, delegates and the ARB audit test are covered on
[Internationalization](Internationalization).

## Drift schema snapshots and the migration harness

[drift_schemas/README.md](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/drift_schemas/README.md) is the policy for that
folder: one committed JSON snapshot per `AppDatabase.schemaVersion`, named
`drift_schema_v<N>.json`, dumped with `drift_dev schema dump` after every bump
(`schemaVersion` is 8 today, so v1–v8 are on disk). **Never rewrite an existing
snapshot in place** — a breaking change means a new `schemaVersion` plus a
documented data-transform step.

`dart run drift_dev schema generate drift_schemas/ test/unit/repositories/_harness/generated/`
turns those snapshots into `schema_v<N>.dart` and the `GeneratedHelper` switch
that returns `DatabaseAtV<N>`. The generated helpers are committed alongside the
snapshots and are consumed by `test/unit/repositories/migration_test.dart`, which
exercises `MigrationStrategy.onUpgrade` on an empty and a seeded database.
`**/*.drift.dart` and `test/unit/repositories/_harness/generated/**` are
excluded from the analyzer.

Neither `drift_dev` command runs in CI, so the snapshots and harness helpers are
not covered by the Analyse job's `git status` gate. `migration_test.dart` is what
catches a forgotten bump: it asserts that `GeneratedHelper.versions` contains
`db.schemaVersion`, which fails until the snapshot and helper for the new version
exist.

What each version changed is on
[Data model and schema](Data-Model-and-Schema).

## Native splash

The splash is configured inline in `pubspec.yaml` under `flutter_native_splash:`
rather than in a separate YAML file: `background_image_android` and
`background_image_ios` both point at `assets/splash/sun-splash.png`, `fullscreen`
is on, `android` and `ios` are enabled and `web` is off. An `android_12:` block
carries explicit `color` and `color_dark` values, because Android 12+ only accepts
a solid background plus a centered image.

Regeneration is a checked-in local step, not a CI one:

```bash
dart run flutter_native_splash:create
```

CI never runs it, so the diff in the platform folders is the source of truth; run
it on a clean branch and commit the full diff (Android `res/` plus
`LaunchScreen.storyboard`) with the config or asset change. `flutter_native_splash`
sits in `dev_dependencies` because it is a CLI that is never imported at runtime.

Do not point the light and dark entries at the same image: `flutter_native_splash`
copies each entry separately, and duplicate light/dark entries once shipped three
extra 704 KB copies. Shared splash asset rules live in
[assets/splash/README.md](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/assets/splash/README.md).

## Dependency hygiene

### Committed `pubspec.lock`

[pubspec.lock](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/pubspec.lock) is committed. The root `.gitignore` ignores
`*.lock` and then re-includes `!/pubspec.lock`, as Dart recommends for
applications. Before that, every CI run resolved packages fresh, so a new
transitive release could change the build with no diff in the repo — the sharpest
case being `sqlite3` 3.x, whose version selects the prebuilt SQLite library that
is downloaded and shipped.

- Every Flutter workflow runs `flutter pub get --enforce-lockfile`: all three
  jobs in `check.yml`, `android-release.yml` and `ios-nightly.yml`. The flag
  fails if the lockfile is missing, disagrees with `pubspec.yaml`, or would
  change. The site and OpenWiki workflows never touch pub.
- To change a dependency: edit `pubspec.yaml`, run `flutter pub get` (or
  `flutter pub upgrade <package>`), and commit `pubspec.yaml` and `pubspec.lock`
  together.
- `pubspec.lock` is in `ios-nightly.yml`'s path filter, so a lockfile-only
  upgrade still triggers the iOS build.

Version pins, the layer-boundary check and the Android/iOS toolchain tables are
documented in [docs/architecture/dependencies.md](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/docs/architecture/dependencies.md).

### Ship only what the app uses

Flutter bundles a dependency's fonts and assets even when `lib/` never imports
them; the unused `material_symbols_icons` once cost about 34 MB. The rules that
follow from that:

- **List assets by file, not by directory.** `pubspec.yaml` lists
  `assets/splash/sun-splash.png` explicitly so the folder's `README.md` is not
  bundled into the app.
- **Do not keep packages that ship fonts or assets without needing them.**
  Packages that ship nothing, such as `json_annotation`, cost no size and may stay.
- **Do not reuse one splash image across the light and dark entries** (see above).
- After adding a package or asset, measure with
  `flutter build apk --analyze-size --target-platform android-arm64` (size analysis
  needs a single ABI) or `unzip -l` the built APK.

### `material_ui` and `cupertino_ui`

Flutter 3.50 deprecates `package:flutter/material.dart` and
`package:flutter/cupertino.dart`. Ledgerly imports
`package:material_ui/material_ui.dart` and `package:cupertino_ui/cupertino_ui.dart`
instead; both are direct dependencies, and `material_ui` re-exports
`package:flutter/widgets.dart`. The framework still ships its frozen Material copy
behind the deprecated library, so the two copies have separate types: ancestor
lookups are keyed by type, and a dependency whose widgets read the theme or
`MaterialLocalizations` must be built on the same copy as the app.

Keeping `material_ui` a direct dependency is load-bearing for code generation:
since Flutter 3.50.2, gen-l10n sees it under `dependencies:` and emits
`AppLocalizations.localizationsDelegates` as `AppLocalizations.delegate` plus
`material_ui`'s `GlobalMaterialLocalizations.delegates`. Without it, gen-l10n
falls back to the deprecated `flutter_localizations` delegates that `material_ui`
widgets cannot read, and a `zh_TW` or `zh_CN` app fails with no
`MaterialLocalizations`. Stray imports are migrated with:

```bash
dart fix --apply --code=migrate_design_widgets
```

## Static analysis and the `riverpod_lint` plugin

[analysis_options.yaml](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/analysis_options.yaml) includes
`package:flutter_lints/flutter.yaml`, turns on `strict-casts`, `strict-inference`
and `strict-raw-types`, and loads `riverpod_lint` **3.2.0** as an
`analysis_server_plugin` through the top-level `plugins:` key. It is not a pubspec
dev dependency, and `custom_lint` is not used. Layer-boundary rules are deliberately
not in this file: they live in `import_analysis_options.yaml` and are enforced by
`test/unit/architecture/layer_boundaries_test.dart` (see
[Layer boundaries](Layer-Boundaries)).

Because a `riverpod_lint` version that cannot resolve on the current Dart SDK is
skipped silently — no error, no diagnostics, a clean run — a passing `dart analyze`
does not prove the plugin ran. [tool/check_riverpod_lint.sh](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/tool/check_riverpod_lint.sh)
writes a temporary `lib/riverpod_lint_probe.dart` containing a public notifier
property and fails unless `dart analyze` reports `avoid_public_notifier_properties`.
Run it after any change to the plugin pin. CI also prefers `dart analyze
--fatal-infos` over `flutter analyze`, because the former waits for the plugin and
reports its warnings every run.

The analyzer's `exclude:` list covers `**/*.g.dart`, `**/*.freezed.dart`,
`**/*.drift.dart`, `**/*.config.dart`, `lib/generated/**`, the Drift harness
output, `.dart_tool/**`, `build/**` and the platform folders. Generated l10n is the
exception: since Flutter 3.50.2 it references no deprecated API, so `lib/l10n/` is
analyzed like the rest of `lib/`.

## Platform-folder constraints

- The platform folders (`android/`, `ios/`, `web/`, `windows/`, `macos/`, `linux/`)
  are excluded from the analyzer, and the layer-boundary scanner reads only
  `lib/**/*.dart`, so nothing in them is checked by either.
- **iOS uses Swift Package Manager only.** There is no `ios/Podfile`; the
  `FlutterGeneratedPluginSwiftPackage` is generated under `ios/Flutter/ephemeral/`.
  `ios-nightly.yml` runs `flutter build ios --no-codesign --debug` and fails if the
  build creates `ios/Podfile` or does not embed `sqlite3.framework`, so adding a
  plugin without a `Package.swift` is a deliberate change that also has to commit
  the generated Podfile and the `Pods-Runner` includes in
  `ios/Flutter/{Debug,Release}.xcconfig`. `macos/` is not a supported target and
  keeps its original CocoaPods setup.
- **Android toolchain versions are pinned in the platform folder**: Gradle in
  `android/gradle/wrapper/gradle-wrapper.properties`, AGP and Kotlin in
  `android/settings.gradle.kts`, with `android.builtInKotlin=true` and
  `android.newDsl=true`. Before adding a plugin, run `cd android && ./gradlew help`
  and check that it configures under the new DSL.
- Splash regeneration writes into `android/app/src/main/res/` and `ios/Runner/`;
  commit that diff with the change that caused it.

Android and iOS build details, including the reasoning behind each pinned version,
are in [docs/architecture/dependencies.md](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/docs/architecture/dependencies.md)
and on [CI and release](CI-and-Release).

## Contributor checklist

1. `flutter pub get --enforce-lockfile`.
2. `dart run build_runner build --delete-conflicting-outputs` after **any** edit to
   a file with a generated part.
3. After an ARB change, `flutter pub get`.
4. After a `schemaVersion` bump: `drift_dev schema dump`, then
   `drift_dev schema generate`, then extend `migration_test.dart`.
5. After a splash config or asset change: `dart run flutter_native_splash:create`.
6. `dart format .`, `dart analyze --fatal-infos`, `tool/check_riverpod_lint.sh`,
   `flutter test test/unit/architecture/`, `flutter test`.
7. Commit the regenerated files in the same commit as their sources.

## Related pages

- [Data model and schema](Data-Model-and-Schema) — Drift tables, DAOs, `schemaVersion` history.
- [State and providers](State-and-Providers) — why a stale `.g.dart` changes runtime behaviour.
- [Internationalization](Internationalization) — ARB layout, locale resolution, delegates.
- [Layer boundaries](Layer-Boundaries) — the rules in `import_analysis_options.yaml`.
- [CI and release](CI-and-Release) — the workflows that enforce all of this.


<details>
<summary>Sources (19 files at <code>bb75480</code>)</summary>

- [`.github/workflows/android-release.yml`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/.github/workflows/android-release.yml)
- [`.github/workflows/check.yml`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/.github/workflows/check.yml)
- [`.github/workflows/ios-nightly.yml`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/.github/workflows/ios-nightly.yml)
- [`.gitignore`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/.gitignore)
- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/AGENTS.md)
- [`analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/analysis_options.yaml)
- [`docs/architecture/dependencies.md`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/docs/architecture/dependencies.md)
- [`docs/architecture/testing.md`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/docs/architecture/testing.md)
- [`docs/plans/2026-04-26-001-feat-m6-integration-polish-plan.md`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/docs/plans/2026-04-26-001-feat-m6-integration-polish-plan.md)
- [`docs/solutions/best-practices/adding-derived-riverpod-provider-to-scoped-analysis-screen.md`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/docs/solutions/best-practices/adding-derived-riverpod-provider-to-scoped-analysis-screen.md)
- [`docs/solutions/performance-issues/flutter-performance-audit-riverpod-lifecycle-and-emit-path-fixes.md`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/docs/solutions/performance-issues/flutter-performance-audit-riverpod-lifecycle-and-emit-path-fixes.md)
- [`docs/solutions/runtime-errors/riverpod-cross-provider-dependencies-assertion-2026-05-10.md`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/docs/solutions/runtime-errors/riverpod-cross-provider-dependencies-assertion-2026-05-10.md)
- [`drift_schemas/README.md`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/drift_schemas/README.md)
- [`l10n.yaml`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/l10n.yaml)
- [`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/lib/data/database/app_database.dart)
- [`pubspec.yaml`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/pubspec.yaml)
- [`test/unit/repositories/_harness/generated/schema.dart`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/test/unit/repositories/_harness/generated/schema.dart)
- [`test/unit/repositories/migration_test.dart`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/test/unit/repositories/migration_test.dart)
- [`tool/check_riverpod_lint.sh`](https://github.com/BigtoC/ledgerly/blob/bb75480275662e757a3f1b6e52d279b6968603bd/tool/check_riverpod_lint.sh)

</details>

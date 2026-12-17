# Test strategy, harness and coverage map

Every test in Ledgerly is a host-side `flutter test` file run on the CI runner: there is no
`integration_test` package, no `test_driver/`, no `flutter drive` and no device job in the
gate. Repository tests use an in-memory Drift database, controller tests use a
`ProviderContainer` with `mocktail` overrides, and "integration" tests are widget tests that
drive the full app shell against an in-memory database. There are no golden tests.

The authoritative sources are [`docs/architecture/testing.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/testing.md)
(the full coverage map and the migration notes) and the *Testing* / *Skills* sections of
[`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md), which carry the authoring rules. This page explains the
shape of the suite, the harness API, the two sets of framework rules that bite hardest
(Drift and Riverpod 3), the migration workflow, and the traps that have already cost time.

## Layout: by architectural layer, not by feature

```
test/
├── unit/
│   ├── app/            # bootstrap, restart, router, Android manifest/signing pins
│   ├── architecture/   # layer_boundaries_test.dart
│   ├── controllers/    # @riverpod controllers, one test per outcome variant
│   ├── core/           # shared helpers
│   ├── l10n/           # ARB audit and per-slice copy checks
│   ├── providers/      # app/providers resolution and wiring
│   ├── repositories/   # Drift repositories, plus _harness/ and migration_test.dart
│   ├── seed/           # first-run seed
│   ├── services/       # device, file, Drive, auth, APK, exchange-rate services
│   ├── use_cases/      # multi-repository coordination
│   └── utils/          # pure logic (parsers, formatters, CSV, geometry helpers)
├── widget/
│   ├── app/            # lib/app/ and lib/ui/core/widgets/
│   ├── features/       # mirrors lib/ui/features/<feature>/, with widgets/ subfolders
│   ├── smoke/          # app_localizations_groups_test.dart
│   ├── theme/
│   └── smoke_test.dart # app-shell boot template
└── integration/        # flow tests across slices
```

The rule for new files is mechanical: a widget test goes in `test/widget/features/<feature>/`,
or `test/widget/app/` when it covers `lib/app/` or `lib/ui/core/widgets/`, and never in the
root of `test/`. Unit files mirror the layer they exercise, so a controller test lives with
the other controllers rather than beside its feature.

A flow test is the same kind of file as any other — a `testWidgets` in `test/integration/`
pumped from `buildTestApp` / `buildBootstrappedTestApp`. A flow with no UI at all (currency
conversion, amount formulas) drives a `ProviderContainer` in a plain `test()` in the same
folder.

## The canonical harness

[`test/support/test_app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/support/test_app.dart) is the shared app-shell
harness, and [`test/unit/repositories/_harness/test_app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/_harness/test_app_database.dart)
is the database half. No test file may fork its own in-memory DB helper.

| API | Contract |
|-----|----------|
| `newTestAppDatabase()` | Fresh `AppDatabase(NativeDatabase.memory())`. `beforeOpen` turns `PRAGMA foreign_keys` on, so FK pre-check tests see real enforcement. The caller closes it (`addTearDown(db.close)` or `tearDown`). |
| `newFileTestAppDatabase(File)` | The same database on disk, for restore and backup tests that swap a file. Imported from the repository harness, not re-exported by `test_app.dart`. |
| `runTestSeed(db)` | Runs `runFirstRunSeed` over the real repositories with `FixedLocaleService('en_US')`. Idempotent — the seed short-circuits on the first-run flag — and wrapped in one transaction. |
| `makeTestContainer({db, extraOverrides})` | A `ProviderContainer` with `appDatabaseProvider` overridden to `db` and `retry: noProviderRetry`, matching production's no-retry policy. Pass `extraOverrides` to pin providers the test must not query live (for example a pre-read `splashGateSnapshotProvider`). |
| `buildTestApp({container})` | `const App()` inside an `UncontrolledProviderScope` backed by that container. The caller owns the container and must `addTearDown(container.dispose)`. |
| `buildBootstrappedTestApp({db})` | Runs the real `bootstrapFor(...)` with `files: noRestoreFiles`, `openDatabase: () async => db` and a `FixedLocaleService('en_US')`, captures the widget passed to `runApp`, and rewraps a `ProviderScope` into an `UncontrolledProviderScope` carrying the same overrides and retry policy. Registers the container dispose itself. Await it inside `tester.runAsync`. |
| `pumpUntilFound(tester, finder)` | Pumps with real delays inside `tester.runAsync` (up to 200 × 10 ms) until the finder matches, then `pumpAndSettle()` and expects exactly one match. For flows whose Drift queries need real async time, or whose spinner never settles under fake time. |
| `noRestoreFiles` | A `DatabaseFileService` whose documents directory is a non-existent path, so `bootstrapFor` finds no staged restore and no `.old` file — it can never swap or roll back. |
| `textScaleBuilder(scale)` | From [`test/support/text_scale.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/support/text_scale.dart): a `MaterialApp.builder` that forces a linear text scaler, used for the 2× checks. |

`buildTestApp` deliberately carries no seed logic: a caller that needs data calls
`runTestSeed(db)` itself, so the empty-database state stays testable. The
`UncontrolledProviderScope` is not cosmetic — with a plain `ProviderScope`, Drift's
stream-query cleanup timers fire during implicit widget-tree teardown and fail the test's
pending-timer assertion; disposing the container in `addTearDown` runs them first.

`test_app.dart` also exports data helpers used by widget and integration tests:
`insertTestTransaction`, `createTestAccount`, `getAccountTypeId`, `getSeededCategoryId` and
`getDefaultAccount`. All of them run repository code and therefore must be awaited inside
`tester.runAsync`. `getDefaultAccount` reads `default_account_id` and then `getById` rather
than using `watchAll().first`, precisely to avoid the stream-subscription cleanup timer that
would otherwise be scheduled under `FakeAsync`.

The repository harness adds fixtures that seed rows with raw SQL so repository tests do not
depend on other repositories: `seedRepositoryFixtures(db)` (USD/JPY/TWD, two categories, one
account type, one Cash account), `seedUsdCurrencyRaw`, `insertCashAccountRaw`,
`newNoRatesExchangeRateRepository` (a real repository whose service fetches nothing),
`FixedLocaleService`, and the `uuidV4` regular expression that `transactions.uuid` must
match.

```mermaid
flowchart TD
    A["Adding a test"] --> B{"What is under test"}
    B -->|"repository, service, use case, util"| C["newTestAppDatabase and direct repository calls"]
    B -->|"controller or provider"| D["ProviderContainer with mocktail overrides"]
    B -->|"one screen or widget"| E["MaterialApp host with AppLocalizations delegates"]
    B -->|"the whole shell or a route"| F["makeTestContainer plus buildTestApp"]
    B -->|"a flow through bootstrap"| G["buildBootstrappedTestApp on noRestoreFiles"]
    B -->|"restore or backup that swaps a file"| H["newFileTestAppDatabase on a temp directory"]
    C --> I["Inside a testWidgets, every Drift query goes in tester.runAsync"]
    F --> I
    G --> I
    H --> I
```

Caption: which harness to reach for, by what the test exercises.

## Drift: `tester.runAsync` for real timers

`testWidgets` runs its body in fake time, and Drift's `NativeDatabase` schedules real timers,
so a query started inside the fake zone may never complete. The rule for the suite:

> **Database setup and direct repository writes before the first `pump` run inside
> `tester.runAsync(...)`** — and so do lookups and reads that assert on the database after
> the flow.

```dart
final db = newTestAppDatabase();
addTearDown(db.close);
await tester.runAsync(() => runTestSeed(db));      // setup before the first pump
final container = makeTestContainer(db: db);
addTearDown(container.dispose);

await tester.pumpWidget(buildTestApp(container: container));
await tester.pump();
await tester.pump(const Duration(seconds: 1));
```

Three boundaries are easy to get wrong:

- **Creating** the `AppDatabase` and the `ProviderContainer` may stay outside `runAsync`;
  queries may not.
- Writes triggered *by a tap* are fire-and-forget and need no `runAsync` — the following
  `pump` calls let the queued timers fire. Only writes a test performs itself do.
- Reads after the flow go back inside `tester.runAsync`: the pending-approval flow asserts
  with `await tester.runAsync(() => pendingRepo.watchAll().first)`.

There is a known limit: mid-test repository writes do **not** propagate to an
already-subscribed Home stream under `FakeAsync`, so a seeded-state flow cannot assert on a
tile appearing after a mid-test insert. Those paths are covered at the widget layer instead
(`transaction_form_screen_test.dart`, `home_screen_test.dart`). A mid-test *preference* write
does propagate: disabling splash from a test re-routes through `SplashGateSnapshot`'s stream
to the router in `test/integration/bootstrap_to_home_test.dart`.

## Riverpod 3 rules

Three behaviours of Riverpod 3 shape almost every test in the suite.

**1. Pass `noProviderRetry` when asserting an error state.** Riverpod 3 retries failing
providers by default (exponential backoff, up to ten attempts) and reports them as loading
while it does, which would hide an error state behind a spinner. Ledgerly disables retry
app-wide with `noProviderRetry` (`Duration? noProviderRetry(int retryCount, Object error) => null`)
in [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart), passed as `retry:` to the root
`ProviderScope`; `makeTestContainer` and `buildBootstrappedTestApp` pass it too. A
`ProviderContainer` built by hand in a test keeps Riverpod's default retry, so tests such as
`settings_screen_test.dart` and `backup_screen_test.dart` pass `retry: noProviderRetry`
explicitly when they assert a failure. See
[Error handling](Error-Handling) for the error-state contract being asserted.

**2. Listen before awaiting `.future`.** A stream or notifier provider with no listener is
paused in Riverpod 3, so `await container.read(provider.future)` can hang. Unit tests add a
subscription first:

```dart
final container = makeContainer();
addTearDown(container.dispose);
container.listen(categoriesControllerProvider, (_, _) {});
```

This is the dominant pattern across `test/unit/controllers/`.

**3. Declare `@Dependencies` in tests too.** `riverpod_lint`'s `provider_dependencies` rule
— enforced in CI by `dart analyze --fatal-infos` — does not see `ProviderContainer` or
`UncontrolledProviderScope` overrides. Any test `main()` or helper that reads a scoped
provider, or pumps a widget annotated with `@Dependencies`, must therefore declare the same
providers with `@Dependencies([...])` from
`package:riverpod_annotation/experimental/scope.dart`. The annotation is lint metadata only.
Copy the names from the lint's "Missing dependencies" message, without the duplicates it
repeats. `test/support/test_app.dart`'s own `buildTestApp` and `buildBootstrappedTestApp`
carry the annotation, which is why every shell test lists `router`, `themeMode`,
`userLocalePreference`, `exchangeRateRepository` and `BackupController` among its
dependencies.

No test makes a live network call. HTTP services are exercised against a mocked `Dio`;
`ExchangeRateService` is stubbed or replaced with `newNoRatesExchangeRateRepository` /
an `exchangeRatesProvider` override, and Google sign-in and Drive are mocked in
`google_auth_service_test.dart` and `google_drive_service_test.dart`.

## Migration tests and the schema-version handoff

[`test/unit/repositories/migration_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/migration_test.dart)
drives Drift's `SchemaVerifier` against **every committed snapshot** in
[`drift_schemas/`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/drift_schemas/README.md) (`drift_schema_v1.json` … `drift_schema_v8.json`),
using the generated helpers in `test/unit/repositories/_harness/generated/`: `schema.dart`
(`GeneratedHelper`) plus `schema_v1.dart` … `schema_v8.dart` (`DatabaseAtV1` … `DatabaseAtV8`).

Three checks defend against a silently passing harness:

1. **Snapshot parity.** The live `AppDatabase.schemaVersion` must equal
   `GeneratedHelper.versions.last`, so bumping the version without dumping a snapshot fails
   immediately.
2. **Empty-DB upgrade loop.** A parametrised loop runs every snapshot older than the live
   schema through `SchemaVerifier.startAt(from)`, `migrateAndValidate(db, db.schemaVersion)`
   and then asserts `PRAGMA foreign_keys` is still `1` — a table rebuild that disables FKs
   must restore the pragma.
3. **Seeded-DB open.** The full first-run seed runs against the live `AppDatabase` and the
   schema is then cross-checked with `validateDatabaseSchema()`, which throws a
   `SchemaMismatch` diff if the committed snapshot drifted from the code.

On top of the loop, each version has a group that seeds a legacy snapshot with raw SQL,
upgrades, and asserts what the step must preserve or rewrite: v1 preserves rows and opens
empty and seeded; v2 keeps a currency while adding `shopping_list_items`; v3→v4 creates
`recurring_rules` and `pending_transactions` and enforces the partial UNIQUE index; v4→v5
creates `exchange_rates` with its FK and `CHECK(rate_scaled_e9 > 0)`; v5→v6 keeps
transactions and reads back a null `amount_formula`; v6→v7 appends `category.investment`
(unless present), and deletes `category.personal` only when nothing references it, archiving
it otherwise (transactions and shopping-list drafts are both exercised); v7→v8 gives every
existing row a distinct v4 UUID and keeps the indexes and FK pragma intact.

### Adding schema v9

`onUpgrade` steps in [`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)
are cumulative `if (from < N)` blocks, and snapshots are append-only.

```text
flowchart TD
    C["Change a Drift table or data rule"] --> V["Bump AppDatabase.schemaVersion"]
    V --> U["Add the if (from < N) step to MigrationStrategy.onUpgrade"]
    U --> D["dart run drift_dev schema dump lib/data/database/app_database.dart drift_schemas/"]
    D --> G["dart run drift_dev schema generate drift_schemas/ test/unit/repositories/_harness/generated/"]
    G --> T["Extend test/unit/repositories/migration_test.dart"]
    T --> R["flutter test test/unit/repositories/migration_test.dart"]
```

Caption: the handoff from a schema change to a green migration suite.

**Never rewrite a merged migration or snapshot in place.** Breaking schema changes require a
new `schemaVersion`, a new `drift_schema_v<N>.json`, and a documented data-transform step.
Two consequences of the current schema that trip up new tests:

- A test that inserts `transactions` rows with **raw SQL** must supply `uuid`, because the
  client-side default applies only to Drift inserts.
- The v4 partial UNIQUE index `idx_pending_recurring_unique_partial` cannot be expressed
  declaratively in Drift, so it is created imperatively in both `onCreate` and the v3→v4
  step.

Schema history and table semantics belong to
[Data model and schema](Data-Model-and-Schema); the codegen commands sit
in [Build and code generation](Build-and-Codegen).

## Enforcement tests

Some tests exist to pin repository rules rather than behaviour:

- **`test/unit/architecture/layer_boundaries_test.dart`** reads
  `import_analysis_options.yaml` and scans every hand-written `lib/**/*.dart` directive. It is
  the only reader of that file and the only place the boundary rules are enforced — see
  [Enforced layer boundaries and import rules](Layer-Boundaries).
- **`test/unit/l10n/arb_audit_test.dart`** parses the four ARB files and asserts key parity
  across `app_en.arb`, `app_zh_TW.arb` and `app_zh_CN.arb` plus the single-key `app_zh.arb`
  pin. It needs no Flutter binding, so it is the cheapest gate on a rogue ARB edit.
- **`test/unit/app/android_in_app_update_manifest_test.dart`** and
  **`android_release_signing_test.dart`** read `AndroidManifest.xml`, `MainActivity.kt`,
  `.github/workflows/check.yml` and `android/app/build.gradle.kts` as text to pin the install
  permissions, the non-exported receiver, the `ledgerly/apk_installer` channel, the
  release-vs-debug build switch, the keystore path and the release-only signing enforcement.
- **`test/unit/providers/provider_graph_test.dart`** resolves every keep-alive repository
  provider against an in-memory database, guarding against a provider that leaks a DAO or
  fails construction.

`riverpod_lint` itself is a CI gate rather than a test: `tool/check_riverpod_lint.sh` writes
a deliberate violation and fails unless the plugin reports it, because an unresolvable
`riverpod_lint` is skipped silently. See [CI and release](CI-and-Release).

## Where each system's coverage lives

Coverage is grouped by system, spread across the layers. The full file-by-file map is the
*Where slice coverage lives* section of
[`docs/architecture/testing.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/testing.md); the shape per system:

- **Conversion** — `exchange_rate_service_test.dart` (ticker building, parsing, response
  handling), the `*_conversion_test.dart` widget tests for the summary strip, transaction
  tile and account tile, and `currency_conversion_flow_test.dart` for the repository refresh
  and persistence path.
- **Charts / the Analysis page** — `analysis_screen_test.dart`,
  `charts_section_test.dart`, `analysis_page_text_scale_test.dart` (the whole page at 2× in
  light and dark with Roboto), `analysis_colors_test.dart` for theme tokens, the card and
  widget tests under `test/widget/features/analysis/widgets/`, the selection / drill-down /
  account-filter / all-period controller tests, `transaction_repository_charts_test.dart` on
  the repository side, and the `chart_display_flow_test.dart` / `analysis_drilldown_test.dart`
  / `analysis_all_period_flow_test.dart` flows. Chart tests that need only the projection
  layer override `chartsFxStatusProvider`, `chartsCurrenciesByCodeProvider` and the
  `analysisCategoriesByIdProvider` / `analysisAccountsByIdProvider` lookups rather than the
  database.
- **App update** — `app_release_service_test.dart` (release asset parsing),
  `app_update_repository_test.dart` (download, SHA-256 verification, reuse of a verified
  file, install outcomes, clean-up), `android_in_app_update_manifest_test.dart`,
  `available_app_update_provider_test.dart`, `app_update_controller_test.dart`, and
  `new_version_badge_test.dart` / `app_update_check_test.dart` for the browser fallback and
  the in-app flow. The Kotlin `PackageInstaller` side has no test harness and is verified by
  hand on a device.
- **CSV import** — the parser/matcher/rounding unit tests, `csv_file_service_test.dart`,
  `csv_import_use_case_test.dart`, `csv_import_controller_test.dart`,
  `csv_import_screen_test.dart`, and the `csv_import_flow_test.dart` /
  `csv_round_trip_flow_test.dart` flows (a Ledgerly export re-imported into a fresh install
  with its UUIDs). Fixtures live in `test/data/`. The write path (`insertImported`,
  `getImportSignatures`) and UUID handling on save and edit are covered in
  `transaction_repository_test.dart`.
- **CSV export** — `transactions_csv_test.dart` (BOM and line endings, asserted on raw
  bytes), `csv_file_service_test.dart` (`save`), `csv_export_use_case_test.dart`,
  `csv_export_controller_test.dart`, `csv_export_screen_test.dart` and
  `csv_export_flow_test.dart`; the read path (`getDateBounds`, `getInDateRange`) sits in
  `transaction_repository_test.dart`.
- **Cloud backup** — the `cloud backup` group in `user_preferences_repository_test.dart` for
  the five preference keys; `backup_repository_test.dart` on a **file** database with mocked
  auth and Drive services (due check, upload-then-prune, clone check, a lost upload response,
  failure mapping, restore round trip and staging); `database_file_service_test.dart` for the
  staged swap, its rollback and confirmation, and every interrupted state;
  `google_drive_service_test.dart` and `google_auth_service_test.dart` against mocks;
  `backup_controller_test.dart`; `bootstrap_restart_test.dart` (the in-process restart
  through the real `bootstrapFor`, and the rollback of a restore that fails at startup, on a
  cold start and on a restart); `bootstrap_order_test.dart`;
  `restore_failed_snack_bar_test.dart`; `backup_screen_test.dart`; the settings tile
  assertions in `settings_screen_test.dart`; `backup_trigger_test.dart` (the automatic backup
  after the first frame and on `onShow`); and `cloud_backup_l10n_test.dart`. Google sign-in,
  Drive and the restart are additionally checked by hand on real devices.
- **Pending transactions** — `pending_controller_test.dart` (the FakeAsync skip window),
  `pending_section_test.dart`, `pending_transactions_screen_test.dart` (rows per day, empty
  and error states, approve, skip with undo, lazy list, 2× text, an in-flight approve
  surviving a row above leaving), the undo/skip-failure cases in `home_screen_test.dart`, the
  `/settings/pending` route and `PendingSnackBars` host in `test/unit/app/router_test.dart`,
  and `pending_approval_flow_test.dart` end to end.

## Authoring rules and known traps

- **No `pumpAndSettle` while a spinner is on screen.** It times out, or it advances fake time
  past a delay and hides a timing bug. Step time explicitly:
  `await tester.pump(); await tester.pump(const Duration(seconds: 1));`.
- **Keypad taps leave a timer.** A test that ends right after tapping a `CalculatorKeypad`
  key first runs `await tester.pump(kDoubleTapMinTime)`; each tap starts a 40 ms
  `MultiTapGestureRecognizer` timer nothing can cancel.
- **The default test font is about twice as wide as Roboto.** A test of fit to a width or a
  phone's height loads Roboto with a `FontLoader` from
  `$FLUTTER_ROOT/bin/cache/artifacts/material_fonts/` in `setUpAll`; the font stays loaded, so
  put that group last in the file.
- **2× text scale asserts rendered size, not just "did not throw".** Host the widget with
  `MaterialApp.builder: textScaleBuilder(2)` and assert the measured size.
- **A `MaterialApp` host needs `supportedLocales`.** Without
  `supportedLocales: AppLocalizations.supportedLocales` a `zh_TW` test silently renders
  English.
- **A lazy `ListView` at 2× does not build lower children.** Scroll the last child into view
  before asserting on it, and check for overflow on both sides of the scroll.
- **`getRect` includes the stretch overscroll.** After a drag past a scroll end the Android
  `StretchingOverscrollIndicator` still scales the content; `getSize` does not. Let the
  animation finish before reading geometry.
- **One pumped app per test where possible.** Pumping a second `UncontrolledProviderScope`
  app inside one `testWidgets` has left a pending timer; passing `key: UniqueKey()` to the
  scope is the alternative used by some screen tests.
- **Goldens are off.** `matchesGoldenFile` was removed and no `.png` fixtures remain under
  `test/`; ask before adding one.
- **Mocktail needs fallbacks.** Register `registerFallbackValue(...)` in `setUpAll` for any
  type used with `any()` in a stub, and stub the repository rather than the DAO whenever a
  controller can be tested that way.

## Running the suite

```bash
flutter test                              # the whole suite
flutter test test/unit/architecture/      # layer boundaries, its own CI step
flutter test test/widget/smoke_test.dart  # one file
dart analyze --fatal-infos                # reliably reports missing @Dependencies
dart format .
tool/check_riverpod_lint.sh               # proves riverpod_lint actually ran
```

CI runs `flutter test test/unit/architecture/` as a separate fast-failing step and then
`flutter test -j "$(nproc)" --reporter expanded`. The full gate list, including the
generated-code drift check that runs before analysis, is in
[CI and release](CI-and-Release).

## Related pages

- [Enforced layer boundaries and import rules](Layer-Boundaries)
- [Error handling](Error-Handling)
- [CI and release](CI-and-Release)
- [Data model and schema](Data-Model-and-Schema)
- [Build, code generation and dependency hygiene](Build-and-Codegen)
- [State and providers](State-and-Providers)
- [Bootstrap and routing](Bootstrap-and-Routing)
- [Exchange rates](Exchange-Rates)
- [Google Drive backup](Google-Drive-Backup)
- [App update](App-Update)
- [Internationalization](Internationalization)


<details>
<summary>Sources (34 files at <code>a32e7f4</code>)</summary>

- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md)
- [`analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/analysis_options.yaml)
- [`docs/architecture/testing.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/testing.md)
- [`docs/solutions/developer-experience/flutter-widget-test-and-device-verification-gotchas.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/solutions/developer-experience/flutter-widget-test-and-device-verification-gotchas.md)
- [`docs/solutions/test-failures/widget-test-getrect-skewed-by-stretch-overscroll-after-drag.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/solutions/test-failures/widget-test-getrect-skewed-by-stretch-overscroll-after-drag.md)
- [`drift_schemas/README.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/drift_schemas/README.md)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)
- [`lib/data/database/tables/transactions_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/transactions_table.dart)
- [`lib/data/seed/first_run_seed.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/seed/first_run_seed.dart)
- [`pubspec.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/pubspec.yaml)
- [`test/data/import_fortune_city_unterminated_quote.csv`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/data/import_fortune_city_unterminated_quote.csv)
- [`test/integration/bootstrap_to_home_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/bootstrap_to_home_test.dart)
- [`test/integration/currency_conversion_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/currency_conversion_flow_test.dart)
- [`test/integration/first_launch_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/first_launch_flow_test.dart)
- [`test/integration/pending_approval_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/pending_approval_flow_test.dart)
- [`test/support/test_app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/support/test_app.dart)
- [`test/support/text_scale.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/support/text_scale.dart)
- [`test/unit/app/android_in_app_update_manifest_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/android_in_app_update_manifest_test.dart)
- [`test/unit/app/android_release_signing_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/android_release_signing_test.dart)
- [`test/unit/app/bootstrap_restart_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/bootstrap_restart_test.dart)
- [`test/unit/architecture/layer_boundaries_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/architecture/layer_boundaries_test.dart)
- [`test/unit/controllers/categories_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/categories_controller_test.dart)
- [`test/unit/controllers/pending_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/pending_controller_test.dart)
- [`test/unit/l10n/arb_audit_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/l10n/arb_audit_test.dart)
- [`test/unit/providers/dio_provider_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/providers/dio_provider_test.dart)
- [`test/unit/providers/provider_graph_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/providers/provider_graph_test.dart)
- [`test/unit/repositories/_harness/test_app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/_harness/test_app_database.dart)
- [`test/unit/repositories/backup_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/backup_repository_test.dart)
- [`test/unit/repositories/migration_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/migration_test.dart)
- [`test/unit/services/exchange_rate_service_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/services/exchange_rate_service_test.dart)
- [`test/widget/features/analysis/analysis_page_text_scale_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/analysis/analysis_page_text_scale_test.dart)
- [`test/widget/features/settings/settings_screen_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/settings/settings_screen_test.dart)
- [`test/widget/smoke_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/smoke_test.dart)

</details>

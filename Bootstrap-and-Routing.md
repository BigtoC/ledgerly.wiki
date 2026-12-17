# Bootstrap sequence, first frame and routing

`lib/main.dart` is a single `await bootstrap()` (guardrail G9, asserted by a static test). Everything ordered lives in `bootstrapFor()` in `lib/app/bootstrap.dart`, a `@visibleForTesting` function whose collaborators — the database opener, the locale service, the `intl` initializer, the splash-preference readers, the seed and the recurring generator — are injectable so tests can spy on the order.

## Before `runApp`

`bootstrapFor` initializes the binding once and then runs the remaining steps inside a local `start()`. The split exists so a restore can finish **without a cold start**, and so a failed restore can re-run the same sequence on the old database.

```mermaid
flowchart TD
    entry["main awaits bootstrap()"] --> binding["WidgetsFlutterBinding.ensureInitialized()"]
    binding --> swap["applyStagedRestore()"]
    swap --> open["openDatabase() runs migrations"]
    open --> intl["initializeDateFormatting en_US, zh_TW, zh_CN"]
    intl --> prefs["Eager preference read"]
    prefs --> seed["runFirstRunSeed() then read defaultCurrency"]
    seed --> confirm["deleteOldDatabase() confirms the restore"]
    confirm --> launch["launch ProviderScope with overrides and App"]
    swap -.->|throws| fail["close the opened database"]
    open -.->|throws| fail
    intl -.->|throws| fail
    prefs -.->|throws| fail
    seed -.->|throws| fail
    confirm -.->|throws| fail
    fail --> decide{"rollBackRestore()"}
    decide -->|true| retry["start(restoreFailed: true)"]
    decide -->|false| rethrow["rethrow the error"]
    retry --> swap
```

The order is a set of hard constraints, not a preference:

1. **Binding** — `WidgetsFlutterBinding.ensureInitialized()` runs outside `start()`, so a re-entry does not repeat it and every plugin call below has a binding.
2. **Staged-restore swap, then open the database** — `await files.applyStagedRestore()` must finish *before* `AppDatabase` is constructed, because `driftDatabase(name: 'ledgerly', native: DriftNativeOptions(databasePath: files.databasePath))` starts resolving the path at that point. `bootstrap()` gives the same `DatabaseFileService` instance to both the swap and Drift, so the file that gets swapped in is the file Drift opens. Opening also runs Drift migrations. The path is `<documents>/ledgerly.sqlite`, the `drift_flutter` default, so no existing data moves.
3. **`LocaleService`** — a synchronous step kept as its own step for the documented order; the first-run seed reads `deviceLocale` for the default-currency fallback.
4. **`intl` locale data** — `initializeDateFormatting` for `en_US`, `zh_TW` and `zh_CN` before any `DateFormat` can run.
5. **Eager preference read** — theme mode, locale, `splash_enabled` and `splash_start_date` are read up front so the router, splash UI, theme and locale all see persisted values on the very first build, with no flash of a default. (`BackupRepository.stageRestore` reads the same preferences before staging a downloaded backup, so a bad backup normally fails on the Backup screen instead of reaching the rollback path.)
6. **First-run seed, then default currency** — `runFirstRunSeed()` short-circuits when `first_run_completed` is set, and it is the step that can write `default_currency`, so the read follows it.
7. **Restore confirmation** — `files.deleteOldDatabase()` runs only after every pre-launch step passed, so the restore is committed before the app can write into the restored file.
8. **Launch** — `runApp` receives a `ProviderScope` whose overrides are: `appDatabaseProvider` (the opened instance), `initialThemeModeProvider`, `initialPreferredLocaleProvider`, `initialDefaultCurrencyProvider`, `splashGateSnapshotProvider` (pre-seeded and bound to the preference streams), and `appRestartProvider`.

The root scope also passes `retry: noProviderRetry`. Riverpod 3 retries failing providers by default with exponential backoff (up to 10 attempts) and reports them as loading while it does; Ledgerly disables that at the root scope and in the shared test harness so screens render their error states and callers awaiting `.future` fail fast. Containers built directly in tests keep Riverpod's default.

### Restore swap, confirmation and rollback

`DatabaseFileService` owns every database file path: the database, the staged `.restore`, the `.restore.part` download target, the backup snapshot, and the `.old` files kept until a restore is confirmed. `applyStagedRestore()` moves a hot journal with its own file — `ledgerly.sqlite-journal` → `ledgerly.sqlite.old-journal` — before `ledgerly.sqlite` → `ledgerly.sqlite.old` and `ledgerly.sqlite.restore` → `ledgerly.sqlite`, because SQLite would otherwise roll the old file's journal into the restored file on first open and corrupt it. Every step is safe to repeat or skip after a process death:

- `.restore` beside the database: move the journal, then the database, then `.restore`.
- `.restore` and `.old` with no database: rename `.restore`.
- `.old` with no database and no `.restore`: a rollback was interrupted, so finish it.
- `.old` beside the database: an unconfirmed restore, left for bootstrap to confirm or roll back.

Confirmation deletes `.old-journal` first and then `.old`, so a stale journal is never paired with a later restore's `.old`. With no restore pending, `applyStagedRestore()` is two `exists` checks (three on a first install) and `deleteOldDatabase()` adds two more before `runApp`.

If any step *before* launch throws, `start()` closes the database it opened and calls `rollBackRestore()`. When there is no `.old` — nothing was restored, or the old database is failing again after its own rollback — the call returns `false` and the error is rethrown, which is what stops a rollback loop. Otherwise `rollBackRestore()` deletes the restored file and its journal, renames `.old-journal` and `.old` back, and `start(restoreFailed: true)` runs again. `App.restoreFailed` then shows the "Restore failed. Your previous data was kept." SnackBar on its first frame, over whichever screen opens first, splash or Home. The guarded window ends at `runApp`: a failure while building the first frame is not rolled back. If the process dies mid-rollback, the next cold start's `applyStagedRestore()` finishes it — quietly, without the message.

The Drive side of a restore (downloading to `.restore.part`, checking the backup, `stageRestore()` and the restart that follows) belongs to [Google Drive backup](Google-Drive-Backup).

## In-process restart and the interim frame

`appRestartProvider` is a scope-overridable provider whose body throws `UnimplementedError`; every `ProviderScope` that `bootstrapFor` launches replaces it. `BackupController.restore` reads it *before* its first await, because the restart disposes the container the controller lives in.

The restart closure launches a blank widget, waits one frame, closes the database and re-enters `start()`:

```mermaid
sequenceDiagram
    participant BC as BackupController
    participant RS as appRestart override
    participant FB as Flutter binding
    participant OS as Old ProviderScope
    participant DB as AppDatabase
    BC->>RS: await restart()
    RS->>FB: launch(const SizedBox.shrink())
    FB->>OS: unmount on the interim frame
    OS->>OS: dispose container, cancel Drift and splash subscriptions
    RS->>FB: await endOfFrame
    RS->>DB: close()
    RS->>RS: await start() opens a new AppDatabase
```

`start()` then re-applies the staged file, opens a **new** `AppDatabase` (a closed Drift database cannot be reopened), re-reads the preferences, skips the seed because the restored file already has `first_run_completed`, confirms the restore, and launches a new `ProviderScope` with fresh one-shot overrides.

The interim frame is required, not cosmetic. Calling `runApp` with the new `ProviderScope` directly would let Flutter keep the old `ProviderScopeState`, which only updates the overrides of its existing container: the `splashGateSnapshotProvider` closure would stay bound to the old preferences repository and the `keepAlive` controllers would keep their state. Changing the widget key does not help either, because the top-level `_rootNavigatorKey` in `router.dart` is shared, so the new `Navigator` would take over the old one's route stack in the same frame. One frame of `SizedBox.shrink()` unmounts the old scope, and `ProviderScopeState.dispose` disposes its container — cancelling the Drift streams and splash-gate subscriptions, closing the shared `Dio` and disposing the `keepAlive` repositories and controllers — before the database is closed.

The new `App`'s first frame then runs recurring generation, the update check and the automatic backup check again; the backup check finds nothing due because the restore wrote `last_backup_at`. On this in-process path, a failure of the *old* database leaves the blank interim frame, since there is no second rollback.

## After the first frame

`App` is a `ConsumerStatefulWidget`. Its `initState` registers an `AppLifecycleListener(onShow: ...)` and a post-frame callback; that callback runs, in order:

```mermaid
sequenceDiagram
    participant App as App state
    participant OF as bootstrap onFirstFrame
    participant FX as ExchangeRateRepository
    participant UP as AvailableAppUpdate
    participant BK as BackupController
    App->>OF: post-frame callback calls onFirstFrame()
    OF->>OF: RecurringGenerationUseCase.execute()
    App->>UP: checkAfter(startupRefresh)
    UP->>FX: awaits startupRefresh or 30 s
    App->>BK: backUpIfDue(after: startupRefresh)
    BK->>FX: awaits startupRefresh or 30 s
```

- **Recurring generation** — `onFirstFrame` is the closure `bootstrapFor` passes in; it runs `RecurringGenerationUseCase.execute()` unawaited and swallows any error, so due-rule processing never blocks or crashes startup.
- **Restore-failed message** — when `restoreFailed` is true, the SnackBar is shown through the `GlobalKey<ScaffoldMessengerState>` the `MaterialApp.router` is given, which is why it appears over splash or Home.
- **Update check** — `availableAppUpdateProvider.notifier.checkAfter(startupRefresh)`. `_requested` makes it once per launch (and once more after an in-process restart, which builds a new container). An unsupported ABI returns before waiting, so no timer starts. On failure only the exception's `runtimeType` is logged and cleanup is skipped; on success `cleanUp(keep:)` deletes stale APKs so only the found release's verified APK survives. See [App update](App-Update).
- **Automatic backup** — `backupControllerProvider.notifier.backUpIfDue(after: startupRefresh)`. The `AppLifecycleListener` makes the same call on `onShow`, when the app returns from the background. It deliberately does **not** use `onResume`, which also fires for the notification shade and the Connect account picker (decision D-17). When the device is not connected, backups are off, or none is due, `backUpIfDue` returns before waiting, so it calls no `google_sign_in` API and starts no timer; when a backup *is* due it waits for the FX refresh (at most 30 s), re-checks — a tap, another trigger, Disconnect or Off may have finished meanwhile — and runs one backup. The controller's working guard keeps it to one at a time, and writing `last_backup_at` starts nothing. See [Google Drive backup](Google-Drive-Backup).

Both post-startup tasks are gated on `ExchangeRateRepository.startupRefresh`, a completer that fires when the first default-currency-triggered refresh settles. The trigger itself is `App.build`: it `ref.watch`es `exchangeRateRepositoryProvider` purely to force the keep-alive repository to instantiate on first build, which registers its DAO and `defaultCurrency` listeners. If something starts `defaultCurrencyProvider` before `App` builds, the repository misses the first value and `startupRefresh` never completes — pinned by `test/widget/app/app_update_check_test.dart`. `checkAfter` and `backUpIfDue` both time out the wait at 30 s so a refresh that never settles cannot cancel them. The FX side is documented in [Exchange rates](Exchange-Rates).

## Splash redirect bridge

There is no "splash route visited and then redirected" flow. The router's own `redirect:` decides, reading a synchronous snapshot of `splash_enabled`:

- when splash is **disabled**, `/` and `/splash` redirect to `/home`;
- when splash is **enabled**, `/` redirects to `/splash`.

`SplashGateSnapshot` (in `lib/app/providers/splash_redirect_provider.dart`) is the bridge between Drift's reactive preference streams and go_router's synchronous `redirect:`. It is a `ChangeNotifier` holding `splashEnabled` and `splashStartDate`, with `updateEnabled` / `updateStartDate` notifying only on a real change. `bindTo(ref, repo)` subscribes to `watchSplashEnabled()` and `watchSplashStartDate()` and registers `ref.onDispose` to cancel both subscriptions and dispose the notifier.

`bootstrapFor` overrides `splashGateSnapshotProvider` with `SplashGateSnapshot.withInitial(enabled:, startDate:).bindTo(ref, preferencesRepo)` — the values already read eagerly in step 5 — and the router passes the snapshot as `refreshListenable`, so a mid-session preference change re-evaluates the redirect. Because the first redirect decision is made from that pre-seeded snapshot, a splash-disabled launch goes straight to `/home` and never constructs `SplashScreen`. The provider's own body (enabled, no start date) is the fallback for harnesses that do not override it. A separate `splashStartDate` stream provider exists for reactive UI; splash display text and the Enter button belong to [Settings and splash](Settings-and-Splash).

## Route table

`routerProvider` builds the `GoRouter` with `initialLocation: '/'`, `debugLogDiagnostics` in debug builds, and the top-level `_rootNavigatorKey`. The three tabs live in a `StatefulShellRoute.indexedStack` whose builder wraps the shell in `PendingSnackBars` and `AdaptiveShell` (`currentIndex` / `onDestinationSelected: shell.goBranch`). Form routes are pushed on the root navigator (`parentNavigatorKey: _rootNavigatorKey`) so they cover the bottom navigation, and `_modalPage` picks `CupertinoPage(fullscreenDialog: true)` on iOS/macOS and `MaterialPage(fullscreenDialog: true)` elsewhere.

| Route | Screen and notes |
| --- | --- |
| `/` | `SizedBox.shrink` placeholder — the redirect resolves it to `/splash` or `/home` |
| `/splash` | `SplashScreen` in a fade `CustomTransitionPage` |
| `/splash/preview` | `SplashScreen(previewMode: true)`, top-level so it covers the bottom navigation; matches the production fade, and its Enter button pops back to Settings |
| `/home` | `HomeScreen`, first shell branch |
| `/home/add` | Modal `TransactionFormScreen` in add mode; `extra['initialDate']` of type `DateTime` seeds the date, any other key or type is ignored |
| `/home/edit/:id` | Modal transaction edit; a non-integer `id` redirects to `/home` |
| `/home/shopping-list` | `ShoppingListScreen` |
| `/home/shopping-list/new` | Modal add-draft form; registered **before** `:itemId` so `new` is not routed into the id path |
| `/home/shopping-list/:itemId` | Modal draft edit; a non-integer `itemId` redirects to `/home/shopping-list` |
| `/analysis` | `AnalysisScreen`, second shell branch |
| `/analysis/search/:categoryId` | `CategorySearchDetailScreen`; requires a valid integer id plus non-empty `q` and `c` query parameters, otherwise redirects to `/analysis` |
| `/settings` | `SettingsScreen`, third shell branch |
| `/settings/categories` | `CategoriesScreen` |
| `/settings/about` | `AboutScreen` on the root navigator, opened from the version label at the bottom of Settings |
| `/settings/manage-accounts/new`, `/settings/manage-accounts/:id` | Modal `AccountFormScreen`; a non-integer id redirects to `/settings` |
| `/settings/recurring` | `RecurringRulesScreen` |
| `/settings/recurring/new`, `/settings/recurring/:id` | Modal `RecurringRuleFormScreen`; a non-integer id redirects to `/settings` |
| `/settings/pending` | `PendingTransactionsScreen` |
| `/settings/import`, `/settings/export`, `/settings/backup` | Modal CSV import, CSV export and backup screens |

Every dynamic segment carries the same defensive pattern: parse the id, and redirect to the parent location when it is not an integer, so a malformed deep link degrades to a list rather than an exception.

### `_AdaptiveFormRoute` and the wide-screen switch

`_AdaptiveFormRoute` is the single source of truth for the form breakpoint constants. It measures via `LayoutBuilder`: below 600 dp the child renders edge-to-edge as before, and at 600 dp or wider it renders inside a centered `Dialog` constrained to 560 dp maximum width with 24 dp inset padding, over a `Colors.black54` scrim inside a `SafeArea`. Every form route — transactions, shopping-list drafts, recurring rules, CSV import/export and backup — goes through it; `_AdaptiveTransactionFormRoute` is only a thin wrapper that builds `TransactionFormScreen` and delegates.

## Verification

- `test/unit/app/bootstrap_order_test.dart` — order proof via spy callbacks, that `runApp` receives a `ProviderScope` with retry disabled and `appRestartProvider` overridden, that recurring generation is deferred until after `runApp`, and static assertions that `lib/main.dart` has exactly one `await` and that `bootstrap()` opens the file its `DatabaseFileService` swaps.
- `test/unit/app/bootstrap_restart_test.dart` — drives the real `bootstrapFor` over a file database in a temp directory: staged restore opened, `.old` deleted before launch, damaged restore rolled back with `restoreFailed`, leftover `.old` cleaned up, rethrow when the old database fails too, and the restart path (interim `SizedBox` frame, staged data picked up, rollback of a bad in-process restore, second restart closing the first database). Its header notes that the captured scopes are never mounted, so the interim-frame *disposal* is covered by a device check rather than by that test.
- `test/unit/services/database_file_service_test.dart` — the file-state cases of the swap and rollback.
- `test/unit/providers/splash_gate_snapshot_test.dart`, `test/unit/app/router_test.dart`, `test/integration/bootstrap_to_home_test.dart` — redirect state machine and the splash-disabled launch that reaches Home directly.
- `test/widget/app/restore_failed_snack_bar_test.dart`, `test/widget/app/backup_trigger_test.dart`, `test/widget/app/app_update_check_test.dart` — the first-frame work and its lifecycle triggers.


<details>
<summary>Sources (14 files at <code>a32e7f4</code>)</summary>

- [`docs/architecture/bootstrap.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/bootstrap.md)
- [`lib/app/app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/app.dart)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/providers/app_restart_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_restart_provider.dart)
- [`lib/app/providers/app_update_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_update_provider.dart)
- [`lib/app/providers/splash_redirect_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/splash_redirect_provider.dart)
- [`lib/app/router.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart)
- [`lib/data/repositories/exchange_rate_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/exchange_rate_repository.dart)
- [`lib/data/services/database_file_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/database_file_service.dart)
- [`lib/main.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/main.dart)
- [`lib/ui/features/settings/backup/view_models/backup_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/backup/view_models/backup_controller.dart)
- [`test/unit/app/bootstrap_order_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/bootstrap_order_test.dart)
- [`test/unit/app/bootstrap_restart_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/bootstrap_restart_test.dart)
- [`test/widget/app/backup_trigger_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/app/backup_trigger_test.dart)

</details>

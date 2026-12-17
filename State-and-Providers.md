# Riverpod providers, controllers and codegen conventions

Ledgerly's reactive state is a single Riverpod 3 graph (`flutter_riverpod ^3.5.0`), generated with `riverpod_generator` and policed by `riverpod_lint`. `lib/app/providers/` is the only place concrete implementations are named; each feature slice's `view_models/` holds its controllers, its `*_state.dart` and its slice-local read-only providers. The contract that ties them together is the `dependencies:` list on every `@Riverpod` declaration and the matching `@Dependencies([...])` annotation on every widget, router and test that can reach a scoped provider.

Which file may import which provider file is an import rule, not a Riverpod convention — the rule table and its test are on [Enforced layer boundaries and import rules](Layer-Boundaries). Startup ordering and the full override list are on [Bootstrap sequence, first frame and routing](Bootstrap-and-Routing); the layer model is summarised on [Architecture overview and layer seams](Architecture-Overview).

## Where the graph is built

```mermaid
flowchart TD
  boot["bootstrapFor: ProviderScope overrides"] --> db["appDatabaseProvider override"]
  boot --> restart["appRestartProvider override"]
  db --> repos["repository_providers.dart: Drift repositories and use cases"]
  svc["service_providers.dart: dio, exchangeRateService, csvFileService, packageInfoService, googleAuthService"] --> repos
  repos --> ctrl["view_models controllers and slice providers"]
  repos --> values["app-level value providers: exchangeRates, appVersion, availableAppUpdate"]
  ctrl --> views["views widgets"]
  values --> views
```

*Provider wiring from the two override slots through app-layer construction to controllers and widgets.*

| Provider file | Builds | Notes |
|---------------|--------|-------|
| `lib/app/providers/service_providers.dart` | `dio`, `exchangeRateService`, `csvFileService`, `packageInfoService`, `googleAuthService` | Only `lib/app/providers/` imports it. It is the one `lib/app/` file allowed to touch platform plugins (`google_sign_in`), and `dio` closes itself through `ref.onDispose(dio.close)`. |
| `lib/app/providers/repository_providers.dart` | every `Drift*Repository`, `AppUpdateRepository`, `BackupRepository`, and the three use cases (`recurringGenerationUseCase`, `csvImportUseCase`, `csvExportUseCase`) | The use-case providers live here so a controller can `ref.read` a use case without importing `data/services/` or `data/database/`, which its import rule forbids. `GoogleDriveService` and `DatabaseFileService` get no provider of their own; `backupRepositoryProvider` constructs them inline. |
| `lib/app/providers/<value>_provider.dart` | app-level values widgets read (`exchangeRatesProvider`, `appVersionProvider`, `availableAppUpdateProvider`, `defaultCurrencyProvider`, theme, locale, splash gate) | Each gets its own file because the widget import rule bans `repository_providers.dart`, `service_providers.dart` and `app_database_provider.dart`. |

The constructed singletons — services, repositories, use cases, the app-level streams and the pre-seeded first-frame values — are all `keepAlive: true`, so their lifetime is the `ProviderContainer`, i.e. one app launch. The only autoDispose providers in `lib/app/providers/` are the derived values `themeMode` and `userLocalePreference`, which each combine a pre-seeded initial value with the live preference stream and are read from widgets.

Two wiring details are worth reading before adding a provider there:

- **`exchangeRateRepositoryProvider` starts the cache pipeline by being read.** The `ExchangeRateRepository` constructor subscribes to the DAO and to default-currency changes immediately. Because Riverpod 3 removed `defaultCurrencyProvider.stream`, the provider bridges the value itself: a local `StreamController<String>` is fed by `ref.listen(defaultCurrencyProvider, ...)` (later values only, no replay) and handed to the repository, and `ref.onDispose(repo.dispose)` plus `ref.onDispose(defaultCurrencies.close)` unwind both. Any new bridge of that shape must register both disposals.
- **`splashGateSnapshotProvider` is a `ChangeNotifier` in a provider.** go_router's `redirect:` is synchronous, so `SplashGateSnapshot.bindTo(ref, repo)` subscribes to the two preference streams, notifies only when a field actually changes, and registers `ref.onDispose` to cancel both subscriptions and dispose the notifier. Its provider body is only the fallback: `bootstrapFor` replaces it with `overrideWith`.

## Required overrides: `appDatabaseProvider` and `appRestartProvider`

Both are override slots with no usable default, and reading either one without an override throws:

```dart
@Riverpod(keepAlive: true, dependencies: [])
AppDatabase appDatabase(Ref ref) => throw UnimplementedError(
  'appDatabaseProvider must be overridden by bootstrap() or a test harness',
);

@Riverpod(keepAlive: true, dependencies: [])
Future<void> Function() appRestart(Ref ref) => throw UnimplementedError(
  'appRestartProvider must be overridden by bootstrap()',
);
```

- **`appDatabaseProvider`** is supplied by `bootstrap()`/`bootstrapFor()` with the opened `AppDatabase`, and by the shared test harness `makeTestContainer` with the test database. Every repository provider transitively depends on it, and widget tests additionally override individual repository providers with mocks, so the repository providers must declare the `dependencies:` that make those override sites legal.
- **`appRestartProvider`** is supplied only by `bootstrapFor`, with the in-process restart a restore calls: launch an interim `const SizedBox.shrink()` frame, await `WidgetsBinding.instance.endOfFrame` so the old scope's container is disposed (cancelling Drift streams, closing the shared `Dio`), close the old database, then re-run `start()`. `BackupController.restore` reads it before its first `await`, because the restart disposes that controller's own container. Tests either go through `bootstrapFor` (`buildBootstrappedTestApp`) or override it themselves, as `test/unit/controllers/backup_controller_test.dart` does with a spy.
- **`dependencies: []` is not decorative.** Both providers are scope-overridable, so without an explicit (empty) `dependencies` list riverpod_lint's `scoped_providers_should_specify_dependencies` fires at every override site.

`test/unit/app/bootstrap_order_test.dart` pins this: the launched widget is a `ProviderScope`, its overrides make `container.read(appRestartProvider)` return normally, and its `retry` callback is the no-retry policy below.

## Riverpod 3 retry is disabled app-wide

Riverpod 3 retries a failing provider by default — exponential backoff, up to 10 attempts — and reports it as loading the whole time. Ledgerly relies on errors surfacing immediately, as they did under Riverpod 2: screens render their error states and callers awaiting `.future` fail fast instead of waiting through the backoff. The policy is a single function in `lib/app/bootstrap.dart`:

```dart
Duration? noProviderRetry(int retryCount, Object error) => null;
```

It is passed as `retry:` to the root `ProviderScope` that `bootstrapFor` launches and to the containers the shared harness builds (`makeTestContainer`, and the container `buildBootstrappedTestApp` recreates from the launched scope's overrides). Containers a test builds directly keep Riverpod's default retry unless that test passes `retry: noProviderRetry` itself — `test/unit/controllers/app_update_controller_test.dart`, `test/unit/providers/available_app_update_provider_test.dart` and several widget tests do, and `test/unit/app/bootstrap_order_test.dart` asserts `retry!(0, Exception(...))` is null. If you add a test whose provider is meant to fail, pass the policy; otherwise a `.future` await can stall for seconds.

## Controllers: stream notifiers over immutable state

A slice controller is a `@Riverpod`-annotated class extending its generated base, whose `build()` returns the slice's state stream:

```dart
@Riverpod(dependencies: [transactionRepository])
class HomeController extends _$HomeController {
  @override
  Stream<HomeState> build() { /* compose, return composer.stream */ }
  Future<void> pinDay(DateTime day) async { /* command */ }
}
```

The state type is immutable Freezed and, when there is more than one shape, a sealed union in the slice's `*_state.dart` (`HomeState.loading | HomeEmpty | HomeData | HomeError`). Riverpod wraps the emitted value in an `AsyncValue`, so a controller read through `ref.watch` gets loading and error from Riverpod; a controller whose design needs the state machine explicit (Home) also maps upstream stream errors into its own error variant. Commands are plain methods: reads return through `AsyncValue`, a command that can fail visibly returns a sealed outcome from the slice's `*_state.dart`, and failures that arrive after the command returns go through an effect listener (`setEffectListener` / `removeEffectListener`) — see [Typed errors, sealed outcomes and effect listeners](Error-Handling).

Recurring mechanics across the controllers:

- **A private `_Composer` builds the state stream.** It owns the upstream repository subscriptions and merges them into one broadcast `StreamController`, so `ref.onDispose` can cancel everything deterministically instead of leaking subscriptions. `HomeController` merges four repository streams through one `_Composer`; `PendingController` and `ShoppingListController` merge one each.
- **Emissions are batched on a microtask.** `_scheduleEmit()` guards with a flag and schedules `_emitIfReady()`, which returns until every upstream value it needs has arrived. That coalescing is deliberate and has been measured — it is on the do-not-"optimise" list in `AGENTS.md`.
- **`build()` closes what the previous run opened.** A `@Riverpod(keepAlive: true)` provider still rebuilds on `ref.invalidate`, dependency churn or hot reload, and Riverpod calls `ref.onDispose` only on full teardown. `AnalysisController`, `CategorySearchDetailController` and `SliceDrilldownController` therefore close the prior emitter and cancel the prior subscription at the top of `build()`, and use a generation counter (`_generation`) so an emission or async callback from an older selection cannot land on the active state. `ChartsController` compares its captured `myGen` the same way.
- **Optimistic local state comes from a cached list.** Controllers that must re-emit synchronously from a command (delete/undo) keep the last rows (`_lastTransactions`, `_lastSlices`, `_lastRows`) so the UI updates without waiting for a repository round trip; the live subscription replaces the cache on its next emission.
- **Pure projections skip the composer.** Where no caching is needed, a slice provider maps the repository stream directly, e.g. `categoriesByTypeProvider(type)` returns `repo.watchAll(type: type, includeArchived: false).map(_sortForDisplay)`.

## Lifecycle: `keepAlive`, autoDispose and families

`@Riverpod()` is autoDispose by default; `keepAlive: true` opts out.

| Choice | Used for | Examples |
|--------|----------|----------|
| `keepAlive: true` | Process-wide wiring, and controllers that own a job that must outlive the screen | every app-layer service, repository, use case and pre-seeded value, the `router`, `ChartsController`, `AnalysisController`, `SliceDrilldownController`, `PendingController`, `AppUpdateController`, `BackupController` |
| autoDispose (default) | Screen-scoped state | `HomeController`, `ShoppingListController`, `CategoriesController`, `RecurringRulesController`, `CsvImportController`, `CsvExportController`, `SettingsController`, `AccountsController`, `CategorySearchDetailController`, and slice providers such as `shopping_list_providers.dart` |

`AppUpdateController` and `BackupController` state the reason in their headers — "keep-alive (not a family, so allowed) so a download keeps going when the user leaves Settings" — and both keep `build()` free of side effects. `ShoppingListController` documents the other half: autoDispose disposes it when the route is popped, while `StatefulShellRoute.indexedStack` keeps it alive across tab switches because autoDispose fires only when there are no listeners.

Two lifecycle rules follow from that:

- **Never put `keepAlive: true` on a family.** Every argument tuple would keep its notifier, its cached rows and its Drift subscription alive for the rest of the session. `categoriesByTypeProvider` says so in its doc comment ("Must NOT be `keepAlive: true`", so the picker frees its subscription on sheet close), and the search-detail family's `keepAlive` was removed after exactly that leak — one live `watchByMemo` query per `(categoryId, query, currencyCode)` ever opened.
- **KeepAlive propagates up the listener chain.** A keepAlive provider that `ref.listen`s or `ref.watch`es another provider needs that dependency to stay alive too, which is why `chartsFxStatusProvider` and `chartsCurrenciesByCodeProvider` are keepAlive — "because the kept-alive `ChartsController` listens to it". Slice-local helper providers that only widgets read stay autoDispose.

### The undo window

`kUndoWindow` is 4 seconds (`lib/core/constants.dart`). `PendingController` (skip), `ShoppingListController` (delete), `RecurringRulesController` (delete), `CategorySearchDetailController` (delete) and `SliceDrilldownController` (delete) all implement the same window: the row is hidden optimistically, the repository is untouched until the timer fires, and Undo cancels without a refetch.

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Pending: command hides the row and starts the kUndoWindow timer
  Pending --> Pending: second command commits the prior id then starts a fresh timer
  Pending --> Idle: undo cancels the timer, repository untouched
  Pending --> Committing: timer fires
  Committing --> Idle: write succeeds
  Committing --> Idle: write fails, row restored, failure effect fired
  Pending --> Idle: dispose cancels the timer and nulls the pending id
```

*The 4-second undo window shared by the pending, shopping-list, recurring-rules, search-detail and drill-down controllers.*

The pieces that make it safe:

- **Optimistic hide.** The pending id or row lives in a private field (`_skippingId`, `_pendingDeleteId`, `_pendingDelete`) that the composer's `_emitIfReady` reads when building the state, so hiding and restoring need no repository write.
- **A second command commits the prior one first.** Every implementation cancels the old timer, commits the prior id immediately, and only then starts a fresh window for the new id.
- **Commit failure restores the row and fires an effect.** The commit clears the pending field first (so a failing `reject`/`delete` leaves the row visible rather than stuck hidden) and reports through the effect listener, because the screen may already have unmounted.
- **`ref.onDispose` nulls the timer and the pending field.** `PendingController` and `ShoppingListController` do this directly; it is what keeps a restart (`appRestartProvider`) from leaving a live timer behind.

The two lifecycle variants differ only in how the notifier survives the screen:

- **A controller that is not a family may simply be `keepAlive: true`.** `PendingController` owns a timer-backed workflow, so keepAlive matches the provider lifetime to the workflow rather than to the widget tree — the skip still commits if the user navigates away or the section unmounts, and the Undo snackbar hosted above the shell can still call `undoSkip`.
- **A family must stay autoDispose and borrow liveness while an undo is pending.** `CategorySearchDetailController` is the reference implementation. `deleteTransaction` takes a `KeepAliveLink` (`_undoLink ??= ref.keepAlive()`) only while a delete is pending and `_releaseUndoLink()` closes it on undo and on both success and failure of `_commitDelete`; `undoDelete` cancels the timer and releases the link. `build()` also nulls the emitter inside `onDispose` behind `identical(_emitter, controller)`, so a late `undoDelete` or a commit that lands after disposal emits nothing instead of throwing `StateError: Cannot add event after closing` — the Undo action on a SnackBar stays tappable for roughly 250 ms after the commit, which is long enough to hit a disposed provider. A rebuild forgets `_undoLink` rather than closing it, because disposing the old `Ref` already dropped its links.
- `KeepAliveLink` is not re-exported by `riverpod_annotation`; the import is `package:flutter_riverpod/misc.dart` with `show KeepAliveLink`.

## The scoping contract: `dependencies:` and `@Dependencies`

Riverpod's scoping contract is declared, not inferred. A provider that reads providers which can be overridden in a scope lists them:

```dart
@Riverpod(
  keepAlive: true,
  dependencies: [appDatabase, transactionRepository],
)
ShoppingListRepository shoppingListRepository(Ref ref) { /* ... */ }
```

Entries are the provider's function name (`appDatabase`, `transactionRepository`) or, for a notifier, its class name (`AnalysisController`, `ChartsSelectionController`); `riverpod_generator` copies the list into the generated provider's `_dependencies` and `_allTransitiveDependencies`. A hand-written provider has no such name slot, so providers written by hand in `view_models/*_providers.dart` (for example `homeCurrenciesByCodeProvider`) declare the same contract by passing provider objects — `StreamProvider.autoDispose(..., dependencies: [currencyRepositoryProvider])` — with their own `@Dependencies([currencyRepository])` annotation alongside.

`dependencies: []` marks a provider that is scope-overridable and has no transitive scopable dependency of its own: the two override slots (`appDatabase`, `appRestart`), the pre-seeded first-frame values (`initialDefaultCurrency`, `initialThemeMode`, `initialPreferredLocale`), the overridable test seams (`exchangeRateService`, `csvFileService`), and app-global controllers that read nothing scoped (`ChartsSelectionController`, `SplashController`).

Three things enforce it, with different reach:

1. **Riverpod's debug assertion.** A `ref.read`/`ref.watch` of a scoped provider that is missing from the caller's list throws inside `build()`. Riverpod turns that into an `AsyncError`, so the screen renders its error branch and *nothing appears in the console* — the failure mode that made `/analysis` search detail show "Something went wrong while searching" on every navigation. Attaching a `ProviderObserver` with `providerDidFail` to the root scope and reverting it after diagnosis is the triage technique.
2. **`riverpod_lint`'s `provider_dependencies` rule.** It flags the missing entry statically. CI runs `dart analyze --fatal-infos`, which waits for the plugin and fails on its warnings; `flutter analyze` reports them only sometimes. `tool/check_riverpod_lint.sh` exists because a `riverpod_lint` version that cannot resolve is skipped *silently* — the script fails unless a deliberate violation is reported.
3. **`scoped_providers_should_specify_dependencies`.** It fires when an overridable provider has no `dependencies:` list at all, which is why the override slots carry `dependencies: []`.

Adding a scoped provider to a controller therefore cascades, and the analyzer only reveals it one wave at a time:

1. the provider's own `dependencies:`;
2. the consuming widget's `@Dependencies([...])` (and, by convention rather than lint, its parent widgets mirroring their children's providers);
3. `lib/app/router.dart`'s `dependencies:` list, followed by regenerating `router.g.dart`;
4. test `main()`s and top-level helpers that reach the screen;
5. a second wave for the *callers* of those helpers, which appear only on the next analyze pass.

`dart fix --apply` does not do any of this; loop `dart run build_runner build --delete-conflicting-outputs` and `dart analyze --fatal-infos` until it is clean. `@Dependencies([...])` comes from `package:riverpod_annotation/experimental/scope.dart` and is lint metadata only — it is used on `main()`, on `bootstrap`, `bootstrapFor` and `start`, on router callbacks, and on any widget or test helper that pumps a scoped provider. Where a test cannot carry the annotation, `ProviderContainer` plus `UncontrolledProviderScope` is the alternative, because the lint does not see container-level overrides.

## `build()` and emit paths stay pure

The rule is that `build()` and any controller emit path do no I/O, create no controller or stream beyond the provider's own, log nothing, and build no per-row formatter:

- `debugPrint` survives into release builds, so charts log `${e.runtimeType}` only — never totals, amounts or memos, which are financial data.
- `MoneyFormatter.format`/`formatBare` and `DateHelpers.formatDisplayDate`/`formatDisplayDateTime` cache their formats; `DateHelpers.formatDayHeader` and `applySplashTemplateSegments` still construct one per call, so calling them per row in a long list is off-limits.
- `ChartsState.loading(previous: _lastEmittedData)` exists so a rebuild renders the previous chart instead of flashing a bare spinner (which also clamps the outer scroll offset).

**A recompute path must track what it has already requested,** because the work it triggers — a network fetch or a database write — can re-emit the stream that invoked it. `ChartsController._emitIfReady` records the currencies it sent to `ExchangeRateRepository.refreshAll` in `_refreshRequested`, scoped to `_refreshRequestedFor` (the current default currency), and clears the set in `build()` and in `retry()`. Without it, any currency the service never returns re-triggered `refreshAll` on every FX emission: 74 fetches in 100 ms, and because `ChartsController` is keepAlive, the loop kept hitting the network while other tabs were showing. Clearing in `build()` is safe only while each selection change that an emission can cause is bounded — the currency auto-switch is gated by `_autoSwitchedToCurrency`, and `clearSlice()` returns early once the slice is already null. Keep that invariant when adding a selection change driven by an emission.

The same shape recurs elsewhere: `BackupController._run` is the single owner of "already requested" (the first frame, `onShow` and every tap all go through it), `AvailableAppUpdate.checkAfter` guards with a `_requested` flag while keeping `build()` side-effect free, and the generation counters in `AnalysisController`, `ChartsController` and `SliceDrilldownController` discard emissions that belong to a superseded request.

## Codegen: regenerate after every edit

Every `@Riverpod` file declares `part '<file>.g.dart'`, and `riverpod_generator` embeds a `sha1` of the annotated provider's source — comments excluded — for hot-reload detection. **Any** edit inside a provider, not only a change to the annotation, therefore leaves the committed `.g.dart` stale:

```sh
dart run build_runner build --delete-conflicting-outputs
```

Commit the regenerated `.g.dart` in the same commit. The reason to care is that a stale `.g.dart` does not fail compilation, it makes the runtime disagree with the source: a `keepAlive: true` present in source but absent from the generated provider leaves it autoDispose (the state of the provider in the search-detail bug), and the `dependencies` list that the assertion reads lives only in the generated file, so an un-regenerated edit still trips the runtime check. The CI Analyse job in `.github/workflows/check.yml` runs `build_runner` and fails if the committed generated files change. Generated `*.g.dart` / `*.freezed.dart` parts are excluded from the analyzer and skipped by the layer-boundary scanner. The wider codegen workflow is on [Build and codegen](Build-and-Codegen).

## Focused tests

| Test | What it pins |
|------|--------------|
| `test/unit/app/bootstrap_order_test.dart` | The launched widget is a `ProviderScope`; its `retry` callback is the no-retry policy; `appRestartProvider` is overridden; step ordering before `runApp`. |
| `test/unit/providers/provider_graph_test.dart` | Every keepAlive repository provider resolves with only `appDatabaseProvider` overridden, and `csvImportUseCase` honours the `csvFileService` override. |
| `test/unit/providers/exchange_rate_repository_provider_test.dart` | The `defaultCurrency` → `ExchangeRateRepository` stream bridge delivers later values only. |
| `test/unit/providers/splash_gate_snapshot_test.dart` | The `ChangeNotifier` bridge's no-op-on-duplicate notification and dispose behaviour. |
| `test/unit/controllers/charts_controller_test.dart` | "requests missing rates once, not on every FX re-emission" — the `_refreshRequested` guard. |
| `test/unit/controllers/category_search_detail_controller_test.dart` | Disposes and cancels the subscription once unlistened; a pending delete outlives its last listener, commits, then disposes; `undoDelete` after the commit disposed the provider is a no-op. |
| `test/unit/controllers/pending_controller_test.dart` | Skip/undo window, and the effect fired when a commit fails. |
| `test/unit/controllers/backup_controller_test.dart` | `restore` reads `appRestartProvider` (overridden with a spy) and the working guard rejects re-entrant commands. |

The harness behind most of them is `test/support/test_app.dart`; the layout rules, the `tester.runAsync` requirement for Drift and the `@Dependencies` convention in tests are on [Test strategy](Test-Strategy).


<details>
<summary>Sources (26 files at <code>a32e7f4</code>)</summary>

- [`.github/workflows/check.yml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/.github/workflows/check.yml)
- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md)
- [`analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/analysis_options.yaml)
- [`docs/architecture/testing.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/testing.md)
- [`docs/solutions/performance-issues/flutter-performance-audit-riverpod-lifecycle-and-emit-path-fixes.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/solutions/performance-issues/flutter-performance-audit-riverpod-lifecycle-and-emit-path-fixes.md)
- [`docs/solutions/runtime-errors/riverpod-cross-provider-dependencies-assertion-2026-05-10.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/solutions/runtime-errors/riverpod-cross-provider-dependencies-assertion-2026-05-10.md)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/providers/app_database_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_database_provider.dart)
- [`lib/app/providers/app_restart_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_restart_provider.dart)
- [`lib/app/providers/repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)
- [`lib/app/providers/service_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/service_providers.dart)
- [`lib/app/router.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart)
- [`lib/core/constants.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/constants.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_controller.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_providers.dart)
- [`lib/ui/features/analysis/search/view_models/analysis_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/search/view_models/analysis_controller.dart)
- [`lib/ui/features/analysis/search/view_models/category_search_detail_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/search/view_models/category_search_detail_controller.dart)
- [`lib/ui/features/categories/view_models/categories_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/view_models/categories_controller.dart)
- [`lib/ui/features/home/view_models/home_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_controller.dart)
- [`lib/ui/features/home/view_models/home_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_state.dart)
- [`lib/ui/features/home/view_models/pending_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/pending_controller.dart)
- [`lib/ui/features/shopping_list/view_models/shopping_list_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/shopping_list/view_models/shopping_list_controller.dart)
- [`test/support/test_app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/support/test_app.dart)
- [`test/unit/app/bootstrap_order_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/bootstrap_order_test.dart)
- [`test/unit/controllers/charts_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/charts_controller_test.dart)
- [`test/unit/providers/exchange_rate_repository_provider_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/providers/exchange_rate_repository_provider_test.dart)

</details>

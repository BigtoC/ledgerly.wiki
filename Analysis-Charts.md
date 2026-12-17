# Analysis tab: charts, search and slice drill-down

The Analysis tab is one screen with two modes. With an empty search field it shows the chart breakdown (`ChartsSection`): a summary strip, a per-bucket trend chart, a pie/legend breakdown, and — once a slice is picked — a transaction list under it. With a query typed into the app-bar field it swaps the charts for memo-search results, which drill into a per-category detail screen. Almost everything here is read-only: the only write in the whole tab is the drill-down list's swipe-to-delete, which goes through the 4-second undo window.

Three controllers own the state, and each owns a different question:

| Controller | Answers | Lifetime |
|---|---|---|
| `ChartsSelectionController` | *What is the user asking for?* — period, anchor, type, dimension, slice, account filter | `keepAlive: true`, no dependencies |
| `ChartsController` | *What does that answer look like as chart data?* — converted, grouped, sorted slices | `keepAlive: true`, scoped to the repository and lookup providers |
| `SliceDrilldownController` | *Which transactions make up the selected slice?* — plus the pending-delete window | `keepAlive: true`, scoped like the charts controller |

The split exists so the data-emitting notifier never has to expose selection getters, which `avoid_public_notifier_properties` forbids. `ChartsController.build()` and `SliceDrilldownController.build()` `ref.watch` the selection, so a selection mutation transparently re-runs the pipeline. Provider scoping and the `@Dependencies` lint are covered in [State and providers](State-and-Providers); this page follows the data.

## The pipeline at a glance

```mermaid
flowchart TD
  Gesture["Period selector, type and dimension chips, legend row, account sheet"] --> Selection["ChartsSelectionController holds an immutable ChartsSelection"]
  Selection --> Range["chartsRange resolves a half-open start and end"]
  Selection --> Filters["selectionFilters returns categoryId, accountId, currencyCode"]
  Range --> Slices["watchByCategory or watchByAccount or watchByCurrency slice stream"]
  Filters --> Slices
  Range --> Buckets["watchTimeBucketsInRange per-bucket per-currency stream"]
  Filters --> Buckets
  Slices --> Gate["ready gate: both slice and bucket payloads landed"]
  Buckets --> Gate
  Gate --> Convert["FX conversion and regrouping into ChartSlice lists"]
  Fx["chartsFxStatus: default currency plus scaled rates"] --> Convert
  Meta["currency, category, account and account-type lookups"] --> Convert
  Convert --> State["ChartsState: data, loading with previous, empty, blocked, error"]
  State --> Cards["ChartsSummaryCard, ChartsTrendCard, pie and legend, SelectedSliceItemsList"]
  Fx -. re-emit on change .-> Convert
  Meta -. re-emit on change .-> Convert
```

One pass of the analysis pipeline: a user gesture changes the selection, which fixes a range and a set of plain filter arguments; two repository streams feed a conversion step that emits a sealed state the chart cards switch on.

There is no SQL in this layer. Every number comes from `TransactionRepository`, whose `watchByCategoryInRange` / `watchByAccountInRange` / `watchByCurrencyInRange` / `watchTimeBucketsInRange` methods wrap the group-by queries in [`TransactionDao`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/transaction_dao.dart) (`watchCategoryTotalsInRange`, `watchAccountTotalsInRange`, `watchCurrencyTotalsInRange`, `watchChartRowsInRange`). The DAO deliberately emits **one row per (group, currency) pair** so the controller can convert before regrouping; the DAO's single shared builder `_watchInRangeByType` joins `categories` for the type predicate and appends one `AND` predicate per non-null filter.

## Selection: the single source of truth for what is asked

`ChartsSelection` is a Freezed value with `period`, `type`, `dimension`, `anchorDate`, `selectedSlice` and `accountFilterId`. The controller's `build()` seeds week / expense / category, anchored to the start of the current week. Every mutation is a pure `state = state.copyWith(...)`, and **every** mutation clears `selectedSlice`, because a drill-down belongs to the data it was picked from:

| Command | Effect besides clearing the slice |
|---|---|
| `setPeriod` | Re-normalises the anchor to the new period's boundary (`PeriodType.all` keeps it as-is) |
| `previousPeriod` / `nextPeriod` | Steps the anchor by one bucket; `previousPeriod` is a no-op on All, `nextPeriod` is a no-op when `isAtCurrentPeriod()` |
| `setAnchor` | Jumps to the period containing a date; no-op on All or when already there |
| `toggleType` | Flips expense ↔ income |
| `setDimension` | Choosing Account clears `accountFilterId` — an account slice and the account filter never coexist |
| `setAccountFilter` | Setting an id while the dimension is Account switches the dimension to Category |
| `toggleSlice` | Tap-toggle: the same slice clears, a different one replaces |
| `clearSlice` | Clears the drill-down; used by the stale-selection self-heal |

`normalizeAnchor` and `shiftAnchor` are pure functions in the same file, so period arithmetic (day, week, month, year, and the anchor-less All) is testable without a container. `ChartsSelectionController` is `keepAlive: true` with an empty dependency list, so the tab remembers the user's period across navigation; the flip side is that stale state must self-heal, which the screen's listeners do.

## `SelectedSlice` stays in the UI layer

`SelectedSlice` is a sealed Freezed union of `SelectedSlice.category(int categoryId)`, `SelectedSlice.account(int accountId)` and `SelectedSlice.currency(String currencyCode)`. It lives under `lib/ui/features/analysis/charts/view_models/` on purpose: it is the chart's drill-down identity and the `selectionKey` a `ChartSlice` carries, and it never crosses the repository boundary.

The **only** crossing point is the free function `selectionFilters(selectedSlice, accountFilterId: ...)`, which returns a plain positional record `(int?, int?, String?)` of `(categoryId, accountId, currencyCode)`:

| `selectedSlice` | `categoryId` | `accountId` | `currencyCode` |
|---|---|---|---|
| `null` | `null` | `accountFilterId` | `null` |
| `category(1)` | `1` | `accountFilterId` | `null` |
| `account(4)` | `null` | `4` | `null` |
| `currency('USD')` | `null` | `accountFilterId` | `'USD'` |

The account variant brings its own `accountId` and ignores the page filter — the two can never coexist because `setDimension(account)` clears the filter and `setAccountFilter(id)` leaves the Account dimension. Both `ChartsController` (for the bucket query) and `SliceDrilldownController` (for the item list) call this one function, which is why the bar chart and the item list always describe the same set of transactions; the unit tests pin all four rows of the table.

## Range resolution happens once

Two providers in `charts_range_providers.dart` own every date window on the tab:

- `chartsDateBounds` wraps `watchDateBounds()` (`MIN(date)` / `MAX(date)` across all rows), so adding or deleting the earliest transaction re-emits it.
- `chartsRange` returns `AsyncValue<ChartsRange>`, a `({DateTime start, DateTime end})` half-open range. Day, week, month and year snap the anchor with `normalizeAnchor` and shift it by one bucket. **All** runs from the first day of the earliest transaction's month to the start of next month, and degenerates to an empty range (`start == end`) when there are no transactions or the earliest month is not before that end.

`chartsRange` watches only `(period, anchorDate)` through a `select`, and on All only the *first* month of the date bounds, so a type toggle, a dimension change, a slice pick, an account filter, or a new latest transaction does not re-query its consumers. Both providers are `keepAlive: true` because the kept-alive controllers watch them. The charts, the summary totals, the account sheet totals and the drill-down list all read this one range — `charts_range_consumers_test.dart` asserts that each consumer queries exactly the range the provider resolves, and `charts_range_provider_test.dart` covers the All-period edge cases (no transactions, only future months, a moving earliest row).

## `ChartsController`: subscribe, gate, convert, emit

`build()` watches the selection and the range, clears `_refreshRequested`, resets the auto-switch flag when the dimension is not Currency, closes the previous emitter and cancels the previous subscriptions, then opens a fresh `StreamController<ChartsState>`. A range error is emitted directly as `ChartsState.error`; otherwise `_resubscribe()` runs. Five `ref.listen` registrations — `chartsFxStatus`, `chartsCurrenciesByCode`, `analysisCategoriesById`, `analysisAccountsById`, `analysisAccountTypesById` — call a shared `reemitIfReady` that re-emits the current chart when FX or label metadata changes without waiting for a new repository row.

`_resubscribe()` bumps the generation counter, clears both cached payloads, emits `ChartsState.loading(previous: _lastEmittedData)` and returns early while the range is still resolving. With a range in hand it opens two subscriptions:

- **Buckets**, always, filtered by `selectionFilters(...)`. Granularity is day for Day, Week and Month, and month for Year and All.
- **Slices**, chosen by dimension: `watchByCategoryInRange(accountId: accountFilterId)`, `watchByAccountInRange()`, or `watchByCurrencyInRange(accountId: accountFilterId)`. Note the account dimension has no account predicate — it *is* the account breakdown.

Emissions are gated: nothing is converted until **both** payloads have landed. If both are empty the controller emits `ChartsEmpty` and drops the cached chart; otherwise, once `chartsFxStatus` has a value, it proceeds. Before converting it collects every currency present in either payload, computes the ones with no rate, and requests a refresh for the new ones (see the guards below).

Grouping differs per dimension:

- **Category and account.** Each `(id, currency)` slice is converted into the default currency and summed by id; unconverted slices are dropped and their codes recorded in `excludedCurrencyCodes`. Labels are resolved in the controller so widgets stay pure: a category's `customName` else its `l10nKey`, an account's name with `icon`/`color` falling back to its account type's. Slices are sorted by converted total descending, and each becomes a `ChartSlice` carrying `fraction`, a palette index and its `selectionKey` (`SelectedSlice.category(id)` or `SelectedSlice.account(id)`).
- **Currency.** Shown in the default currency when every currency has a rate; if any slice lacks one, **nothing** is converted: each slice keeps its own source currency, `grandTotalMinorUnits` and `fraction` are null, `mixedCurrencies` is true, and `bucketTotals` is emptied when any bucket currency is unconverted. Currency slices colour from `code.hashCode.abs() % kCategoryColorPalette.length` and carry no icon — they stand in for the missing axis labels.
- **Bucket totals** are built the same way in both paths: convert each bucket row, sum by `bucketStart`, drop unconverted rows, sort oldest first.

Two commands round it off. `retry()` clears `_refreshRequested`, then either invalidates `chartsDateBoundsProvider` (when the range never resolved) or re-subscribes. `dismissAutoSwitchBanner()` clears `autoSwitchedFromCategoryDimension` and re-emits the last data with `copyWith` so the banner disappears without a refetch.

### Missing rates, and the guards that keep the pipeline honest

Three separate mechanisms exist purely to stop the read pipeline from feeding itself.

**`_refreshRequested` prevents the FX upsert → status emit → refresh loop.** Each rate upsert re-emits `chartsFxStatus`, which re-runs the conversion path; without a record of what has already been asked for, a currency the rate service never returns (an unsupported code, or an offline fetch) would trigger `refreshAll` on every emission forever, forever. The controller keeps `_refreshRequested` (codes already requested) alongside `_refreshRequestedFor` (the default currency that set refers to). Only `missingCurrencies.difference(_refreshRequested)` is passed to `ExchangeRateRepository.refreshAll`, and the set is cleared in `build()` / `retry()` so a failed fetch gets exactly one fresh attempt per selection change, and reset outright when the default currency changes. `charts_controller_test.dart` runs the real FX repository and a service that resolves EUR but never TWD, and asserts the fetch count stays at 1 while slices re-emit, becomes 2 after `retry()` and 3 after a period change.

```mermaid
sequenceDiagram
  participant C as ChartsController
  participant FX as chartsFxStatus
  participant R as ExchangeRateRepository
  participant DB as exchange_rates table
  C->>FX: read scaled rates for the active currencies
  C->>C: diff against the requested set
  C->>R: refreshAll for the new codes only
  R->>DB: upsert the fetched pairs
  DB-->>FX: metadata stream re-emits
  FX-->>C: ref.listen triggers a re-emit
  C->>C: known codes are already in the requested set, so no new fetch
```

The bounded refresh loop: only the codes not yet requested reach the rate service, so the round trip terminates even for a currency that can never be resolved.

**Generation counters stop stale emissions.** `ChartsController` increments `_generation` on every `_resubscribe()` and captures it as `myGen`; the bucket listener, the slice listener and both `onError` callbacks compare against it and drop anything from a superseded generation. `SliceDrilldownController` does the same in `build()`, and passes the captured generation into its undo timers and commits so a timer that fires after a selection change does nothing. `AnalysisController` uses the same idea in the search path, where a slow `co` memo stream must not land on a faster `coffee` result.

**`Loading(previous:)` avoids scroll-offset clamping.** `_resubscribe()` never nulls `_lastEmittedData`, so the loading state carries the previous `ChartsData`. `ChartsSection` renders that previous payload straight into `_ChartBody` — deliberately not a `Stack` with a dim overlay, so the chart widget's element survives the loading→data transition and fl_chart's own state is not remounted on every slice tap. The `stateAsync.when` call also sets `skipLoadingOnReload` and `skipLoadingOnRefresh`, because the provider's `AsyncLoading` fires between stream swaps when `build()` re-runs. Without both, the chart area would briefly shrink to a bare spinner inside the outer `SingleChildScrollView`, collapsing the scroll extent and clamping the user's offset — the same class of jump the reveal logic below is built to avoid.

### Multi-currency auto-switch to the currency dimension

When every active currency lacks a rate, the category dimension has nothing to draw. On a cold start (no previous chart), for **week + category**, the controller auto-switches instead of blocking: it sets `_autoSwitchedToCurrency`, then mutates the selection out-of-band in a `Future.microtask` so the rebuild comes from the selection notifier rather than from inside a stream emission. The next pass runs in the currency dimension, which degrades gracefully (source-currency slices) and reports `autoSwitchedFromCategoryDimension: true`; `ChartsSection` shows a `MaterialBanner` above the chart, and the controller resets the flag on any subsequent non-currency dimension. If the conditions do not hold — a warm chart, or another period — the emit is `ChartsState.blockedByMissingRates(previous: _lastEmittedData)`, which keeps the prior chart visible under a rates-required banner with a Retry action.

Partial data is not blocked: the surviving slices convert, and the dropped codes surface through `excludedCurrencyCodes` and a ribbon above the chart.

## The account filter

`accountFilterId` is a page-wide constraint that every range consumer honours: `ChartsController` passes it as `accountId` to the category/currency slice queries and to the bucket query, `chartsNetByCurrency` limits the summary totals to it, and `SliceDrilldownController` folds it into `selectionFilters`. The account sheet is the one place that deliberately ignores it — `chartsAccountFilterOptions` watches only `chartsRange` and `type`, converts per-account subtotals into the default currency, and lists every active account plus the filtered account when that one has since been archived, ordered by amount with ties broken on repository order.

Two invariants keep the filter coherent with the dimension, and both live in the selection controller rather than the widgets: choosing the Account dimension clears the filter, and picking an account while the dimension is Account switches the dimension to Category. The account slice's item list offers a bridge button ("see categories in …") that calls `setAccountFilter(accountId)`, which is exactly that second transition. A stale filter (the filtered account was deleted while the selection outlived the screen) is cleared by a listener in `AnalysisScreen` once the accounts map no longer contains the id.

## Drill-down: one slice, its transactions, and a delete you can undo

`SliceDrilldownController.build()` resets every piece of mutable state (emitter, subscription, undoTimer, pending id, committed ids, in-flight commit, cached rows), registers a `ref.listen` on `chartsFxStatus`, and reads the selection:

- **No selected slice** — it returns an empty stream and never touches the repository (`AsyncValue.loading` in the container is the idle state).
- **Range error** — `addError`; **range still loading** — wait, the resolved range rebuilds.
- **Otherwise** — subscribe to `watchTransactionsForSliceInRange(start, end, type, ...selectionFilters)`, which orders `date DESC, id DESC` and applies no row cap, because the header count must reflect the whole slice. Committed ids are pruned from `_committedDeleteIds` as soon as the repository stream stops containing them.

Visible rows are computed from a cache rather than from the last stream emission alone, so a pending delete re-renders instantly. Two filters apply: ids in `_committedDeleteIds` are hidden until the stream catches up, and — except in the currency dimension, where source currencies are the point — rows whose currency has no rate to the default currency are hidden, matching the chart's own exclusions. That is why an FX change re-emits cached rows.

`delete(id)` starts the `kUndoWindow` (4 s) timer and stamps `pendingDeleteId`; the row stays in the list at reduced opacity and ignores pointers, so the list header and the chart slice stay in lockstep until commit. A second `delete` first commits the prior pending row, and `_commitOnce` de-duplicates an in-flight commit for the same id. `undoDelete()` cancels the timer and re-emits — the repository is never touched.

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Pending: delete sets pendingDeleteId and starts the undo timer
  Pending --> Idle: undoDelete cancels the timer
  Pending --> Pending: a second delete commits the prior row first
  Pending --> Committing: timer fires, repository delete
  Committing --> Idle: success, row hidden by committed ids until the stream drops it
  Committing --> Idle: failure, id removed and the failed effect fires
```

The pending-delete lifecycle: `pendingDeleteId` drives both the muted row and the undo snackbar, and the repository is only touched when the window expires.

Failures are reported as effects, not state: a failed commit removes the id from `_committedDeleteIds`, clears the pending id and calls the `SliceDrilldownEffectListener` with `SliceDrilldownDeleteFailedEffect`, which `SelectedSliceItemsList` turns into a generic snackbar. The widget rebinds the listener in `didChangeDependencies` (clearing first) and again in `dispose` (without clearing), because typing a search unmounts the list while the keep-alive controller still commits the pending delete; the listener closure holds only the messenger and message, never the `State`. A failed *forced* commit during a second `delete` aborts the whole operation: no new pending id is set. And a selection change cancels any pending delete before re-subscribing, which the unit tests assert.

### The `keepAlive` pattern, and how the two lists differ

The sibling search detail controller is the reference for the auto-dispose-plus-link pattern: `CategorySearchDetailController` is an ordinary (auto-disposing) family provider that takes `ref.keepAlive()` into `_undoLink` the moment a delete becomes pending, and closes that link on commit or undo. That keeps the provider — and therefore its timer and the commit — alive after the screen pops, while leaving nothing retained once the delete settles.

`SliceDrilldownController` is `keepAlive: true` outright instead, because the item list is not a route: it unmounts and remounts on every selection change and on every search toggle, and its state must be rebuilt from scratch in `build()` anyway. It compensates for the permanent lifetime by resetting all pending state per build and by gating timers on the generation counter. `ChartsController`, its range providers and the analysis lookups are `keepAlive` so that navigation and tab switches do not tear the pipeline down and restart it; the cost is that each is expected to self-heal, which the screen-level listeners do.

## The chart cards around the pipeline

`ChartsSection` is the only widget that reads `chartsControllerProvider`. Its `forState` switch maps the five `ChartsState` variants onto three shapes: a chart body (data, or the previous data under loading/blocked), an in-card message (cold loading, empty, error), and the blocked banner plus the previous chart. Loading, empty, blocked and error bodies all render inside `inCard`, so the breakdown card's title and dimension chips stay mounted and the layout does not jump between states.

Three things happen here rather than in the controller:

- **Stale-selection self-heal.** A `ref.listen` on the charts provider clears `selectedSlice` when the latest `ChartsData` no longer contains a slice with that `selectionKey`, or when the state transitions to empty, error, or blocked-without-previous. Without it a drill-down could survive the row it refers to.
- **Auto-scroll on selection.** Selecting a slice lifts the trend card (or the legend card when no trend chart is shown, e.g. Day or a mixed-currency currency view) to the top of the page so the filtered bar chart and the drill-down list are in view; clearing the selection scrolls back until the whole pie is visible. Because the drill-down rows arrive asynchronously and grow in through an `AnimatedSize`, the reveal *follows* later content-size changes for a two-second window, and stops the moment the user drags or the card reaches the top. The integration test covers the late-arriving rows, the user drag cancels it, a resize long after does not move the page, and the Day-period path with no trend card.
- **Period animation.** `‹`/`›`, swipes and the period picker step the selection through a direction queue and a slide transition keyed on `(period, anchor)`; the generated `SlideTransition` key reads the live selection, not the chart data, so the previous payload does not mislabel the slide direction.

`SelectedSliceItemsList` receives the `ChartSlice` whose `selectionKey` matches the selection, so the header total it prints is the pie slice's own amount. It renders 50 rows at a time behind a "Show N more" step, because the rows sit in a non-lazy `Column`. The header also shows a stale-rate notice when a row's rate metadata is older than an hour.

## The search sub-slice

Search is a separate pipeline that shares the same lookups and the same undo contract, and the Analysis screen swaps between them: the idle state renders `ChartsSection` in a `SingleChildScrollView`, results replace it in a `ListView`, and the app-bar account filter button hides while the search field is expanded.

`AnalysisController` (`keepAlive: true`) composes `watchByMemo(query)` with `analysisCategoriesById` and emits `AnalysisState` — idle, loading with previous results, results, or empty. `updateQuery` cancels the debounce timer and the active subscription, bumps the generation counter, and re-subscribes 300 ms later, so a slow stream for a prefix cannot land on a longer query. Empty or whitespace input short-circuits to idle; the DAO independently short-circuits a blank memo query to `[]` so a broken deep link cannot dump the table. A `ref.listen` on the category map regroups the cached `_lastTransactions`, so renaming, archiving or recolouring a category re-renders results without a new transaction row arriving.

`CategorySearchDetailController` is the family provider behind the detail screen, keyed by `(categoryId, query, currencyCode)`. It pre-fills synchronously from the settled parent results when the query matches, so the detail page paints rows before Drift answers, then keeps a live `watchByMemo` subscription so edits made in the modal edit screen flow through. `_buildState` filters to the category and currency, hides committed and pending ids, and groups by local start-of-day, newest first. One deliberate wrinkle: when the only matching row is the one being deleted, the controller still emits a data state with an empty `days` list carrying `pendingDelete`, rather than the empty state — going straight to empty would drop the undo affordance for the user deleting their last matching transaction.

## What pins this behaviour

| Test | Covers |
|---|---|
| `test/unit/controllers/charts_controller_test.dart` | Default state, period/type/dimension re-subscribes, empty emission, grouping and conversion, partial vs total missing rates, the auto-switch and its dismissal, the one-shot rate request guard |
| `test/unit/controllers/charts_controller_slice_test.dart` | `selectionKey` per dimension, and re-emission when an account type's icon or colour changes |
| `test/unit/controllers/charts_controller_account_filter_test.dart` | That the filter reaches the slice and bucket queries, combines with a slice, and clears back to all accounts |
| `test/unit/controllers/charts_range_provider_test.dart`, `charts_range_consumers_test.dart` | Range math, the anchor-less All period, and that every consumer queries that range |
| `test/unit/controllers/slice_drilldown_controller_test.dart` | Pending delete and undo, the forced prior commit, failed commit, stale emissions and errors from a superseded generation, FX-driven re-emits, and the four `selectionFilters` translations |
| `test/integration/analysis_drilldown_test.dart` | The end-to-end tab: tapping a legend row filters the buckets, the list shows the expected rows, tapping again clears and restores the totals; plus the auto-scroll behaviours |
| `test/unit/controllers/analysis_controller_test.dart`, `test/widget/features/analysis/category_search_detail_screen_test.dart` | Debounce and generation guards in search, the detail grouping and its undo window |

## Related pages

- [State and providers](State-and-Providers) — Riverpod scoping, `@Dependencies`, and the keep-alive conventions these controllers follow.
- [UI system](UI-System) — the card, sheet and scroll shells the analysis surfaces reuse.
- [Money and currency](Money-and-Currency) — minor-unit arithmetic and the conversion helper the controller calls.
- [Exchange rates](Exchange-Rates) — `chartsFxStatus`, `refreshAll`'s single-flight behaviour, and rate freshness metadata.
- [Test strategy](Test-Strategy) — where the fake-clock and integration harnesses used above live.


<details>
<summary>Sources (22 files at <code>a32e7f4</code>)</summary>

- [`lib/core/constants.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/constants.dart)
- [`lib/data/database/daos/transaction_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/transaction_dao.dart)
- [`lib/data/repositories/transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart)
- [`lib/ui/features/analysis/charts/view_models/account_filter_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/account_filter_providers.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_controller.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_net_total_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_net_total_providers.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_range_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_range_providers.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_selection_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_selection_controller.dart)
- [`lib/ui/features/analysis/charts/view_models/selected_slice.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/selected_slice.dart)
- [`lib/ui/features/analysis/charts/view_models/slice_drilldown_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/slice_drilldown_controller.dart)
- [`lib/ui/features/analysis/charts/views/charts_section.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/charts_section.dart)
- [`lib/ui/features/analysis/charts/views/selected_slice_items_list.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/selected_slice_items_list.dart)
- [`lib/ui/features/analysis/search/view_models/analysis_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/search/view_models/analysis_controller.dart)
- [`lib/ui/features/analysis/search/view_models/category_search_detail_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/search/view_models/category_search_detail_controller.dart)
- [`test/integration/analysis_drilldown_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/analysis_drilldown_test.dart)
- [`test/unit/controllers/charts_controller_account_filter_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/charts_controller_account_filter_test.dart)
- [`test/unit/controllers/charts_controller_slice_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/charts_controller_slice_test.dart)
- [`test/unit/controllers/charts_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/charts_controller_test.dart)
- [`test/unit/controllers/charts_range_consumers_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/charts_range_consumers_test.dart)
- [`test/unit/controllers/charts_range_provider_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/charts_range_provider_test.dart)
- [`test/unit/controllers/charts_selection_controller_account_filter_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/charts_selection_controller_account_filter_test.dart)
- [`test/unit/controllers/slice_drilldown_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/slice_drilldown_controller_test.dart)

</details>

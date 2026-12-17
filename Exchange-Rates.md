# Exchange-rate fetch, cache and refresh policy

Ledgerly shows converted totals and charts in the user's default currency, using rates fetched from a hosted Cloudflare Worker conversion API. Rates are **advisory display data**: they are cached in their own Drift table, never used for settlement, and never rewrite a persisted `amount_minor_units` or a row's `currency`. Every converted figure is rendered with a `≈` qualifier so the reader knows it is approximate. Converting, truncating and formatting belong to [Money and currency](Money-and-Currency); this page covers where the numbers come from, how they are stored and when they are refreshed.

## Pieces and where they live

| Layer | File | Responsibility |
| --- | --- | --- |
| Service | `lib/data/services/exchange_rate_service.dart` | Dio GET against `FOREX_API_URL`, ticker query building, defensive parsing into `FetchedRate` records |
| Table | `lib/data/database/tables/exchange_rates_table.dart` | Forward-only `exchange_rates` rows with `rate_scaled_e9` and a unique pair index |
| DAO | `lib/data/database/daos/exchange_rate_dao.dart` | `watchAll`, `upsertAll`, `distinctCurrenciesAcrossAllTables` — no business logic, no deletes |
| Repository | `lib/data/repositories/exchange_rate_repository.dart` | Default-currency subscription, single-flight refresh, sanity filter, scaling, both read streams, `startupRefresh` |
| Providers | `lib/app/providers/repository_providers.dart`, `service_providers.dart`, `exchange_rates_provider.dart` | Wiring, plus the widget-readable `exchangeRatesProvider` |

Two layer rules shape this layout. `services_forbid_upstream_and_siblings` keeps `lib/data/services/` out of `domain/models/` and `data/repositories/`, so the service returns anonymous Dart records and the repository — not the service — owns scaling, filtering and persistence. And because `widgets_forbid_data_internals` forbids UI files from importing `app/providers/repository_providers.dart`, the rate map reaches widgets through its own file: `exchangeRatesProvider` in `lib/app/providers/exchange_rates_provider.dart` is a `keepAlive` stream of `Map<String, int>` keyed `from→to`. See [Layer boundaries](Layer-Boundaries).

## The loop

```mermaid
sequenceDiagram
    autonumber
    participant DC as defaultCurrencyProvider
    participant Repo as ExchangeRateRepository
    participant DAO as ExchangeRateDao
    participant Svc as ExchangeRateService
    participant API as Conversion API
    participant UI as UI tiles and charts

    DC->>Repo: new default currency code
    Repo->>DAO: distinctCurrenciesAcrossAllTables
    DAO-->>Repo: every currency code in use
    Repo->>Svc: fetchRates with foreign to default pairs
    Svc->>API: GET FOREX_API_URL with tickers
    alt response arrives
        API-->>Svc: JSON array of rate entries
        Svc-->>Repo: FetchedRate records, malformed entries skipped
        Repo->>Repo: reject rates outside 1e-6 to 1e6
        Repo->>DAO: upsertAll via insertOrReplace
        DAO-->>UI: watchRates and watchRatesMetadata re-emit
        UI->>UI: convert amounts and re-emit charts
    else exception thrown
        Repo->>Repo: log runtimeType only, cached rows untouched
    end
```

Caption: the default-currency-driven refresh loop, from the emission that starts it to the UI rebuilding on the new snapshot.

The write path has exactly one mutation point — `ExchangeRateDao.upsertAll` — and both read streams (`watchRates` returning `Map<String, int>`, and `watchRatesMetadata` returning `Map<String, ExchangeRateMetadata>` with `rateScaledE9` plus `fetchedAt`) are pure transforms over `dao.watchAll()`. Drift replays the current rows to a new subscriber, so a rebuilt tile or chart slice sees the cached snapshot immediately instead of waiting for a fetch.

## Request shape and endpoint configuration

`ExchangeRateService` holds `static const _baseUrl = String.fromEnvironment('FOREX_API_URL')` and issues one `GET` to it with a single `tickers` query parameter. Consequences a deployer or maintainer must know:

- **The URL exists only at compile time.** It is never hardcoded; release and CI builds pass `--dart-define=FOREX_API_URL=${{ vars.FOREX_API_URL }}` (`.github/workflows/android-release.yml`, `.github/workflows/check.yml`), and the IDE run configuration for local work supplies its own value. A build compiled without the define has an empty base URL, so every fetch fails and the app simply keeps whatever cached rates it has.
- **Timeouts come from the shared client.** `exchangeRateServiceProvider` wraps the app-wide `dioProvider` (10 s connect and receive timeouts), so this integration inherits the same transport configuration as the GitHub release service. See [In-app update check and APK install](App-Update).
- **Pairs are validated before they are concatenated.** Each `(from, to)` record must match `^[A-Za-z]{3}$`; failing pairs are dropped, and if nothing valid remains the method returns `const []` without any HTTP call. Valid pairs become a lowercased, comma-joined ticker list (`hkdusd,eurusd`).
- **Parsing is defensive and never throws on a bad entry.** Response entries that are not maps, whose `rate` is not a `num`, whose `from`/`to` are not strings, whose codes fail the ISO shape, or whose `rate <= 0` are skipped. Codes are uppercased, `rate` is widened to `double`, and `fetched_at` is parsed as ISO-8601 with a fallback to the current time when missing or unparsable. A transport or HTTP failure surfaces as a `DioException`, which the repository swallows.

## The cache: forward-only scaled-e9 rows

`exchange_rates` stores one row per pair, keyed by a unique index on `(base_currency, quote_currency)`:

| Column | Shape |
| --- | --- |
| `base_currency`, `quote_currency` | `TEXT NOT NULL REFERENCES currencies(code)` — the FK, with `PRAGMA foreign_keys = ON` at open, means a rate row can only ever describe currencies the app already knows |
| `rate_scaled_e9` | `INTEGER` with `CHECK(rate_scaled_e9 > 0) NOT NULL`, holding `round(rate × 10⁹)` |
| `fetched_at` | `DATETIME`, the upstream `fetched_at` or fetch time |

The scaling happens in `_upsertValidRates` as `(r.rate * 1000000000).round()`. A fixed scale was chosen over a numerator/denominator fraction because the API hands back a `double`: a fraction would pretend to preserve digits already lost at parse time. The 10⁹ scale gives roughly nine decimal digits and, per the table comment, tops out around ≈9.2e9 before the int64 column would overflow — comfortably above the sanity ceiling below.

**Only forward rows exist.** The repository always writes `from = foreign currency`, `to = default currency` and never an inverse; readers therefore look up exactly `'FROM→DEFAULT'`. Rows are never deleted: the DAO exposes no delete, `upsertAll` uses `InsertMode.insertOrReplace` on the pair index so a re-fetch replaces that pair, and after a default-currency change the previous default's rows stay behind — unused by lookups until the user switches back. A populated table is therefore not a list of the pairs the UI needs. The table and index were introduced in schema migration v5 (`from < 5`), so an upgrade from v4 creates them on first open.

## Refresh triggers and coalescing

Nothing refreshes on a timer, and cached rates never expire; a stale rate keeps being used. Four paths write rates:

1. **Default-currency emission.** The repository's constructor subscribes to the `defaultCurrency$` stream and calls `refreshAll(code)` on every value. Pairs are not read from a currency catalogue: `distinctCurrenciesAcrossAllTables()` collects distinct codes from `accounts` (archived rows included — the query has no filter), `transactions` and `pending_transactions`, and `_doRefreshAll` drops the default currency and maps the rest to `(from: c, to: defaultCurrency)`. With no foreign currency in use it returns before calling the service.
2. **On-demand single pairs via `fetchRate(from, defaultCurrency)`.** `TransactionFormController.save` starts one after a successful save of a non-default-currency transaction (read before the write, fired after it, so a saved row is never reported as failed). `AccountFormActions.save` collects non-default currencies into a 30-second debounce window and fetches each pending code once when it fires, so rapid account saves do not each hit the network.
3. **Post-import sweep.** `CsvImportController.commit` calls `refreshAll(defaultCurrency)` once if any imported currency differs from the default — one refresh covers the whole import, never per row.
4. **Chart-driven recovery.** `ChartsController` asks for `refreshAll(fx.defaultCurrencyCode)` when the currencies in the current slices have no cached rate. A `_refreshRequested` set, reset in `build()` and whenever the default currency changes, keeps each currency to one attempt per selection: without it, a currency the service never returns would re-trigger on every FX re-emission it caused.

`refreshAll` is guarded so these callers never stack network requests:

```mermaid
flowchart TD
    A["refreshAll(defaultCurrency)"] --> B{"a flight is in progress?"}
    B -- "no" --> E["start _doRefreshAll"]
    B -- "yes" --> C{"in-flight default matches?"}
    C -- "yes" --> D["await the existing future and return"]
    C -- "no" --> F["await the existing future, then start a new flight"]
    F --> E
    E --> G["sanity-filter and upsert, or swallow the failure"]
    G --> H["clear _inFlight only if it is still this flight"]
```

Caption: the single-flight guard, including the wait-then-restart branch for a rapid default-currency toggle.

A same-currency call returns the in-flight future; a different-currency call awaits the current flight and then starts its own, so a fast USD → EUR → USD toggle ends with one USD fetch and one EUR fetch rather than three overlapping requests. The `identical(_inFlight, fut)` check in the `finally` block is what keeps the second caller's flight from being cleared by the first caller's completion.

**Failure is swallowed by design.** `_doRefreshAll` and `fetchRate` both catch `on Exception`, log only the exception's `runtimeType` (`ExchangeRateRepository.refreshAll failed (DioException)`), and return. Because nothing deletes rows, a failed refresh leaves every previously cached rate in place; the UI keeps converting with the last known values. Note the catch covers `Exception` only — an `Error` is not swallowed.

## The sanity filter

`_passesSanityBounds` runs on every fetched rate, including the very first fetch on a cold start, so no cached baseline is needed to judge a value:

- `rate <= 0` is rejected (the service already drops these; the belt-and-braces check keeps the `CHECK(rate_scaled_e9 > 0)` constraint unreachable).
- Anything below `1e-6` or above `1e6` is rejected, with the value-free log line `ExchangeRateRepository: rate outside plausible range`. The envelope is deliberately absolute and conservative — it covers JPY/USD ≈ 0.0067 through BTC/USD ≈ 100000 without admitting nonsense, and per-pair tightening is deferred.

There is no "drift multiplier" comparison against the cached rate. A legitimate currency move must not be blocked because the cache is old, so the range filter is the only guard. Rejected entries are dropped before the companion list is built, so they never reach the DAO; surviving rows are still upserted in the same batch.

## The `startupRefresh` gate

The repository exposes `Future<void> get startupRefresh` — a `Completer` completed exactly once, inside the `whenComplete` of the *first* default-currency-triggered refresh. It therefore settles on all three outcomes: success, a swallowed failure, or "no foreign pairs to fetch". Two other startup behaviours await it as a barrier rather than duplicating FX logic:

- **The app-update check.** `AvailableAppUpdate.checkAfter(ready)` awaits `exchangeRateRepositoryProvider.startupRefresh` with a 30 s `timeout` whose `onTimeout` swallows, so an FX fetch that never settles cannot cancel the update check; it also returns before waiting on unsupported ABIs.
- **The automatic backup.** `BackupController.backUpIfDue({required Future<void> after})` returns early when not connected, off or not due, otherwise waits on the same future (again capped at 30 s) and re-checks due-ness before backing up.

Both are started from `App`'s first-frame callback, which reads `exchangeRateRepositoryProvider.startupRefresh` twice. `App.build` also `ref.watch`es `exchangeRateRepositoryProvider` purely to force instantiation, so its DAO and default-currency listeners register on first build.

That ordering is load-bearing. `exchangeRateRepositoryProvider` bridges `defaultCurrencyProvider` into a `StreamController` through `ref.listen`, which forwards later values only — Riverpod 3 has no `.stream`, and replaying the already-held value would be wrong for other consumers. If something started `defaultCurrencyProvider` early enough for its first value to land before the repository existed, the repository would miss that value and `startupRefresh` would never complete. `test/widget/app/app_update_check_test.dart` pins the ordering and fails loudly in that case rather than letting the update check silently stop.

## Readers and consumers

- **`watchRates()`** → `Map<String, int>` of `from→to` to `rateScaledE9`, surfaced through `exchangeRatesProvider`. `AccountTile`, `SummaryStrip` and `TransactionTile` look up `'$code→$defaultCurrency'` and convert through `CurrencyConverter.convertMinorUnits`. A missing key does not guess: the converted line is hidden, the account's converted total is omitted, and the summary strip falls back to per-currency figures for the affected codes.
- **`watchRatesMetadata()`** → `Map<String, ExchangeRateMetadata>` adding `fetchedAt`. `chartsFxStatus` joins it with the default currency into a `ChartsFxStatus` that treats `from == defaultCurrency` as rate `1e9` and exposes `scaledRate`, `convert` and `metadataForPair`. `ChartsController` re-emits on every FX status change and blocks with "missing rates" when every active currency lacks one; the drilldown item list shows `analysisRatesStale` ("Using last known exchange rates") when any row's rate was fetched more than an hour ago. See [Analysis charts](Analysis-Charts) and [Settings and splash](Settings-and-Splash).

## Security and privacy constraints

- **The endpoint is environment-supplied only.** `String.fromEnvironment('FOREX_API_URL')` is the sole source; there is no in-code fallback URL. Changing the endpoint is a build-time configuration change.
- **Requests carry currency pairs and nothing else.** The query string is purely `tickers=hkdusd,eurusd`. No memo, category, account name, transaction text or user identifier is ever attached.
- **Logs carry the runtime type only.** Both catch sites log `${e.runtimeType}`, and the range rejection logs no rate or currency code, because an exception object from Dio would embed the URL plus the pair list. This is the repo-wide "no financial data in logs" rule.
- **TLS is delegated to the platform.** The worker endpoint uses the OS-managed CA trust store; certificate pinning is not implemented and is documented as a follow-up if the threat model changes. A MITM could corrupt a displayed total, but not a persisted financial record — which is exactly why rates are advisory.
- Adding a new caller is safe only if it stays within these constraints: read rates through the repository or `exchangeRatesProvider`, never construct a URL, and never log the pair set.

## Tests that pin this behaviour

- `test/unit/repositories/exchange_rate_repository_test.dart` — forward-only upsert (`USD→EUR` absent), rejection of `<= 0` and of rates below `1e-6` / above `1e6`, three concurrent `refreshAll` calls invoking `fetchRates` once, silent `fetchRate` failure, the `startupRefresh` lifecycle (pending before the first emission, pending while fetching, completed on throw and on no pairs, second emission harmless), and the `watchRatesMetadata` snapshot.
- `test/unit/services/exchange_rate_service_test.dart` — ticker string, uppercasing, integer JSON rates, malformed and non-positive entries skipped, `DioException` propagation, invalid ISO codes producing no HTTP call.
- `test/unit/providers/exchange_rate_repository_provider_test.dart` — the provider bridge: each default-currency value triggers a refresh with pairs derived from the database.
- `test/widget/app/app_update_check_test.dart` — the update check runs only after the startup FX fetch resolves.
- `test/unit/controllers/charts_controller_test.dart` — missing-rate refresh is requested once per currency and not on every FX re-emission.

Related pages: [Money and currency](Money-and-Currency), [Error handling](Error-Handling), [Analysis charts](Analysis-Charts), [Settings and splash](Settings-and-Splash), [State and providers](State-and-Providers), [Data model and schema](Data-Model-and-Schema), [Bootstrap and routing](Bootstrap-and-Routing).


<details>
<summary>Sources (26 files at <code>a32e7f4</code>)</summary>

- [`.github/workflows/android-release.yml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/.github/workflows/android-release.yml)
- [`.github/workflows/check.yml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/.github/workflows/check.yml)
- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md)
- [`import_analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/import_analysis_options.yaml)
- [`lib/app/app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/app.dart)
- [`lib/app/providers/app_update_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_update_provider.dart)
- [`lib/app/providers/exchange_rates_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/exchange_rates_provider.dart)
- [`lib/app/providers/repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)
- [`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)
- [`lib/data/database/daos/exchange_rate_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/exchange_rate_dao.dart)
- [`lib/data/database/tables/exchange_rates_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/exchange_rates_table.dart)
- [`lib/data/repositories/exchange_rate_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/exchange_rate_repository.dart)
- [`lib/data/services/exchange_rate_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/exchange_rate_service.dart)
- [`lib/ui/features/accounts/view_models/accounts_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/view_models/accounts_providers.dart)
- [`lib/ui/features/accounts/views/account_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/account_tile.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_controller.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_providers.dart)
- [`lib/ui/features/analysis/charts/views/selected_slice_items_list.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/selected_slice_items_list.dart)
- [`lib/ui/features/home/views/summary_strip.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/summary_strip.dart)
- [`lib/ui/features/settings/backup/view_models/backup_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/backup/view_models/backup_controller.dart)
- [`lib/ui/features/settings/csv_import/view_models/csv_import_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_import/view_models/csv_import_controller.dart)
- [`lib/ui/features/transactions/view_models/transaction_form_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart)
- [`test/unit/providers/exchange_rate_repository_provider_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/providers/exchange_rate_repository_provider_test.dart)
- [`test/unit/repositories/exchange_rate_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/exchange_rate_repository_test.dart)
- [`test/unit/services/exchange_rate_service_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/services/exchange_rate_service_test.dart)
- [`test/widget/app/app_update_check_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/app/app_update_check_test.dart)

</details>

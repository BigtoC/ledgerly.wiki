# Architecture overview and layer seams

Ledgerly follows the Flutter team's layered architecture: three layers — **UI** (`lib/ui/`), **domain** (`lib/domain/`) and **data** (`lib/data/`) — with two folders beside them: `lib/app/` wires the layers together, and `lib/core/` holds helpers any layer may import. Each layer may only talk to the layer adjacent to it, and that rule is enforced at the import level rather than by convention (see [Enforced layer boundaries and import rules](Layer-Boundaries)).

The reason the seams matter in this codebase is concrete: the persistence layer is Drift, whose generated row classes change shape every time a table changes. If those row types reached the UI, every schema edit would ripple through screens. The seams below are what stop that.

> [`PRD.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/PRD.md) is the authoritative spec; the summaries in [`docs/architecture/`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/README.md) are agent-facing extracts, and this page is a mental model for them.

## The layers and what each owns

| Folder | Layer | Owns |
|--------|-------|------|
| `lib/ui/` | UI | Feature slices of `views/` widgets plus `view_models/` controllers, immutable `*_state.dart` states, slice-local `*_providers.dart` and pure helpers. Shared theme and adaptive widgets live in `lib/ui/core/`. |
| `lib/domain/` | Domain | `models/` — pure Freezed domain models; `use_cases/` — work that coordinates several repositories. |
| `lib/data/` | Data | `database/` (Drift tables, DAOs, `AppDatabase`), `repositories/` (single source of truth), `services/` (external I/O), `seed/` (first-run seed). |
| `lib/app/` | Wiring | `bootstrap.dart`, `router.dart`, `app.dart` and `providers/` — the only place concrete implementations are constructed. |
| `lib/core/` | Shared | Non-widget helpers: money formatting, icon and colour registries, date helpers, CSV codecs, constants, the `url_launcher` wrapper. No widgets, no repositories, no UI imports. |
| `lib/l10n/` | Generated | Localizations generated from the ARB files. |

## The call path

```mermaid
flowchart TD
  view["views/ widget"] -->|"reads state, calls commands"| ctrl["view_models/ controller"]
  ctrl -->|"single-repository work"| repo["data/repositories/ SSOT"]
  ctrl -->|"cross-repository work"| uc["domain/use_cases/"]
  uc --> repo
  uc -.->|"one db.transaction"| db
  repo -->|"DAO queries and watches"| db["data/database/ Drift tables, DAOs"]
  repo -->|"external IO"| svc["data/services/"]
  svc --> ext["SDKs and platform plugins"]
  repo -.->|"returns Freezed domain models, never Drift rows"| ctrl
```

Widget → controller → repository → DAOs, drawn top-down: services sit behind repositories, use cases sit above them, and the only type that travels back up is a domain model.

Every arrow in that diagram has a counterpart in the import rules: widgets may not import `data/` or use cases at all, controllers may not import `data/database/` or `data/services/`, use cases may not import `ui/` or `app/`, repositories may not import use cases. The full rule table and its test are on [Enforced layer boundaries and import rules](Layer-Boundaries).

## Seam 1 — repositories are the single source of truth

Only `data/repositories/*` write to Drift or to `flutter_secure_storage`. Controllers, use cases and widgets never construct Drift `Insertable` rows, never call a DAO `.insert()`, and never touch secure storage. That is the SSOT rule, and it holds even for the code that reads and writes the same tables: a use case orchestrating several repositories still goes through repository methods, never through DAOs.

The `transactions` repository states the shape explicitly — it is "SSOT for `transactions`. Owns every write path to the Drift `transactions` table" — and lists the invariants that are enforced there and nowhere else: integer minor-unit arithmetic for every amount, currency foreign-key pre-checks that throw a typed exception before Drift can surface an opaque `SqliteException`, and repository-owned `createdAt` / `updatedAt` timestamps rather than SQL defaults. Those invariants are described in [Domain invariants that are expensive to retrofit](Domain-Invariants).

Two conventions keep the seam testable:

- **Interface plus `Drift*` implementation.** `transaction_repository.dart` declares `abstract class TransactionRepository` and `final class DriftTransactionRepository implements TransactionRepository` in the same file, so a widget test can override the provider with a mock and a repository test can run the real implementation against in-memory SQLite (the shared harness is `test/unit/repositories/_harness/test_app_database.dart`).
- **No interface when there is no second backend.** `ExchangeRateRepository` is a single concrete class whose doc comment records the decision: extract an interface only if a second backend appears.

Repositories return `Stream<T>` built on Drift's `.watch()`, so reactivity is the default rather than a manual refresh pattern. Failure types crossing repository boundaries live in `repository_exceptions.dart` and all extend `RepositoryException`; see [Typed errors, sealed outcomes and effect listeners](Error-Handling).

## Seam 2 — Drift data classes never leave repositories

Drift generates a data class per table. Those stay **inside** the repository file: each repository's private mapping helper (`_toDomain`) converts a row into a Freezed model from `lib/domain/models/` and only the model is returned. `TransactionRepository` says it in its header comment — "Drift data classes never leave this file" — and the layer rules enforce the rest: `data/database/` may not be imported by `ui/`, `domain/` or `app/`, and the Drift packages themselves are banned from `ui/` and from use cases.

What this buys is a one-file blast radius for schema churn. Adding a column, renaming one or splitting a table changes the Drift table, the DAO and the repository's `_toDomain` / companion builders — not a widget, not a controller, not a Freezed model unless the domain genuinely gained a concept. The schema itself, its ten tables and the migration workflow are described in [Drift database, tables and migrations](Data-Model-and-Schema).

The same seam appears in read shapes: `watchByCategoryInRange`, `watchByAccountInRange`, `watchByCurrencyInRange` and `watchTimeBucketsInRange` return domain slice models (`CategorySlice`, `AccountSlice`, `CurrencySlice`, `TimeBucketSlice`) rather than raw aggregate rows, so chart code never learns the SQL that produced them.

## Seam 3 — services behind repositories

`lib/data/services/` owns external I/O and nothing else: it may import external SDKs and `core/`, and is forbidden from importing repositories, `data/database/`, domain models, use cases, UI or `app/`. Because it cannot reach the domain models, a service returns **anonymous Dart records or SDK types** — `ExchangeRateService.fetchRates` returns `List<FetchedRate>` where `typedef FetchedRate = ({String from, String to, double rate, DateTime fetchedAt})`. There is no `data/models/` folder; the import rules keep a ban on it as a tripwire in case it comes back.

The split of responsibility is consistent across integrations:

- The service makes the call (FX Dio requests, GitHub release lookup and APK download, Drive v3 REST, the `ledgerly/apk_installer` platform channel, `path_provider` paths); the repository decides what is done with the result — persisting it, verifying a SHA-256, pruning, staging a restore.
- Platform plugins are wrapped the same way: `package_info_plus` lives behind `PackageInfoService`, `url_launcher` behind `core/utils/system_browser.dart`, `google_sign_in` behind `GoogleAuthService`. Widgets and controllers never import a plugin.

App-layer construction follows the same boundary. `lib/app/providers/service_providers.dart` builds the services (`dio`, `exchangeRateService`, `csvFileService`, `packageInfoService`, `googleAuthService`) and, per its own header comment, "only `lib/app/providers/` imports this file". `repository_providers.dart` consumes it to build the concrete `Drift*Repository` implementations, `AppUpdateRepository`, `BackupRepository` and the use cases. `GoogleDriveService` and `DatabaseFileService` get no provider of their own — `backupRepositoryProvider` constructs them inline.

## Seam 4 — controllers expose state plus commands

Each `view_models/*_controller.dart` owns an immutable Freezed state and typed command methods. Widgets read state and call commands; they never mutate state directly and never perform data-layer work — grouping, formatting, aggregation — inside `build()`.

`HomeController` is the canonical example. Its state is a Freezed sealed union declared in `home_state.dart` (`HomeState.loading | .empty | .data(...) | .error`), and its commands are plain methods: `pinDay`, `selectPrevDay`, `selectNextDay`. A private `_Composer` class owns the four upstream repository subscriptions (`watchByDay`, `watchDaysWithActivity`, `watchDailyTotalsByType`, `watchMonthNetByCurrency`) and merges them into one broadcast `Stream<HomeState>`, so `ref.onDispose` can cancel them deterministically instead of leaking a long-lived timer. The command layer is where UI-only state lives: the selected day, the today anchor, and the calendar-day stepping bounds never reach a repository.

Two rules complete the contract:

- **The controller decides empty versus data.** `HomeState.empty` is the first-run state (no transaction history at all), while a gap day with an empty `transactionsForDay` stays inside `HomeData` — so the widget renders a variant instead of inspecting lists.
- **Reads and commands fail differently.** A controller read through `AsyncValue` gets loading and error from it; a command that can fail in a way the user must see returns a Freezed sealed outcome declared in the slice's `*_state.dart` instead of throwing. Details are on [Typed errors, sealed outcomes and effect listeners](Error-Handling); the provider and codegen conventions are on [Riverpod providers, controllers and codegen conventions](State-and-Providers).

A slice may also co-locate read-only providers in `view_models/*_providers.dart` for lookups a screen needs but should not fetch itself. `homeCategoriesByIdProvider`, `homeAccountsByIdProvider` and `homeCurrenciesByCodeProvider` in `home_providers.dart` exist precisely so `home_screen.dart` compiles without a repository import, and they read with `includeArchived: true` so historical rows still resolve.

## Seam 5 — use cases only for cross-repository work

`lib/domain/use_cases/` holds exactly three files, and each one exists because it coordinates several repositories (or a repository and a file service) rather than for ceremony:

| Use case | Why it is one |
|----------|---------------|
| `recurring_generation_use_case.dart` | Finds due rules and creates pending rows across the recurring-rules and pending-transaction repositories, atomically. |
| `csv_import_use_case.dart` | Loads, dedupes and commits an imported file across transactions, categories, accounts, account types and currencies plus the file service. |
| `csv_export_use_case.dart` | Reads three repositories and owns the save-dialog call, so controllers never import `data/services/`. |

Single-repository work stays in the controller. The rule of thumb is in the source: "Add one only when the work coordinates several repositories."

Two boundaries make use cases safe to extend:

- **One transaction, no DAOs.** A use case may import `data/database/app_database.dart` and nothing else under `data/database/`, so it can take `AppDatabase` and run one `db.transaction` across repositories. It never touches a DAO, a table or a Drift type. `RecurringGenerationUseCase` uses this to wrap a whole pass in one outer transaction and each rule in a nested `db.transaction` — which Drift translates to a `SAVEPOINT`, so a single failing rule rolls back only itself and the per-rule `catchUpCap` of 12 keeps a long-silent daily rule from flooding the queue.
- **Repositories never call up.** `repositories_forbid_upstream` bans `domain/` except `models/` inside `data/repositories/`, so the dependency arrow between repositories and use cases only points one way. The use cases are built in `repository_providers.dart` for the same reason the repositories are: a controller can `ref.read` a use case without importing `data/database/`.

## `app/` is the only place implementations are named

`lib/app/providers/repository_providers.dart` builds every `Drift*Repository` and every use case; `service_providers.dart` builds the services. The isolation that matters is provider-level, not just import-level:

- Under `lib/ui/`, only `view_models/*_controller.dart` and `view_models/*_providers.dart` may import `repository_providers.dart`. No UI file may import `service_providers.dart` or `app_database_provider.dart`, so no widget and no controller can build a service or an `AppDatabase`.
- Controllers and slice providers may not re-export `repository_providers.dart` or anything under `data/repositories/`, which would hand widgets what their own rule forbids.
- App-level values widgets *do* read get their own small files instead — `exchange_rates_provider.dart` (`exchangeRatesProvider`), `app_version_provider.dart` (`appVersionProvider`), `app_update_provider.dart` (`availableAppUpdateProvider`).

`appDatabaseProvider` has no default value: it throws unless `bootstrap()` or a test harness overrides it. `appRestartProvider` is likewise a required override. Both overrides and the full startup order are described in [Bootstrap sequence, first frame and routing](Bootstrap-and-Routing); the harness that supplies them in tests is described in [Test strategy](Test-Strategy).

## Folder layout inside a slice

```text
lib/ui/features/
├── home/
│   ├── view_models/      home_controller.dart, home_state.dart, home_providers.dart, pending_*.dart
│   └── views/            home_screen.dart, summary_strip.dart, transaction_tile.dart, ...
├── transactions/
│   ├── view_models/      transaction_form_controller.dart, keypad_state.dart, amount_formula.dart, ...
│   └── views/            transaction_form_screen.dart, calculator_keypad.dart, ...
├── analysis/
│   ├── views/            analysis_screen.dart, analysis_search_field.dart   (no view_models/ here)
│   ├── charts/
│   │   ├── view_models/  charts_controller.dart, charts_state.dart, selected_slice.dart, ...
│   │   └── views/
│   └── search/
├── settings/
│   ├── view_models/
│   ├── views/
│   ├── csv_import/  csv_export/  backup/     (sub-slices, each with view_models/ and views/)
└── ...
```

`view_models/` and `views/` are **flat per slice**: there is no `widgets/` subfolder under `views/`. A slice's routed `*_screen.dart`, its section widgets and its small label helpers all sit directly in `views/`. `view_models/` likewise holds `*_controller.dart`, `*_state.dart`, `*_providers.dart` and pure helpers side by side (`amount_formula.dart`, `keypad_state.dart`, `selected_slice.dart`).

Two reasons make that flatness load-bearing rather than stylistic:

- **The boundary rules key on the path.** `widgets_forbid_data_internals` and `controllers_forbid_db_and_services` split `lib/ui/` by folder plus file-name suffix (`*_controller.dart`, `*_providers.dart` directly in a slice's or sub-slice's `view_models/`). A file named `*_controller.dart` that sits under `views/` still lands in the widget rule. Because the split is path-and-suffix based, a new view or pure helper is covered without editing the rule list, and the test asserts every `lib/ui/` file matches exactly one rule.
- **Sub-slices nest under their parent** and get their own `view_models/` and `views/`: `analysis/charts/`, `analysis/search/`, `settings/csv_import/`, `settings/csv_export/`, `settings/backup/`. That is what keeps `analysis/` itself down to a `views/` folder with no `view_models/` — the chart pipeline, its selection state and its drill-down controller live in `analysis/charts/view_models/`, not in a shared bucket.

Display helpers stay with the slice that owns them (`category_display.dart` in `categories/views/`, `account_type_display.dart` and `currency_display.dart` in `accounts/views/`): they are l10n string functions, not shared widgets, so they do not belong in `ui/core/`. And `lib/core/` holds no widgets at all — the theme and adaptive shell live in `ui/core/`.

## Where the seams show in practice

The clearest end-to-end demonstration of all five seams is the Analysis chart drill-down: the selection identity is a Freezed sealed `SelectedSlice` held in `ui/features/analysis/charts/view_models/`, and `selectionFilters` translates it into plain `(categoryId, accountId, currencyCode)` filter arguments before any repository is called, so the data layer never sees a UI type. That flow — chart streams, currency conversion, the drill-down row stream and the delete/undo lifecycle — is documented in [Analysis and charts](Analysis-Charts) rather than repeated here.

The other seams show up as short, repeated patterns when reading the code:

- A screen watches `homeControllerProvider` and renders `HomeState` variants; it never reads a repository, because lookups arrive through `home_providers.dart`.
- A form controller calls a repository method and returns a sealed outcome; the widget `switch`es on it instead of `try`/`catch`ing ([error handling](Error-Handling)).
- A cross-repository operation becomes a use case in `domain/use_cases/`, is constructed in `repository_providers.dart`, and takes `AppDatabase` only to run one transaction.
- An external integration adds a service that returns records, plus the repository method that persists or acts on them — never a Drift call from the caller.

## Related pages

- [Enforced layer boundaries and import rules](Layer-Boundaries) — the regex rules, the scanner test and the shrink-only baseline.
- [Drift database, tables and migrations](Data-Model-and-Schema) — what the repositories sit on top of.
- [Riverpod providers, controllers and codegen conventions](State-and-Providers) — how the wiring and state machinery are built.
- [Typed errors, sealed outcomes and effect listeners](Error-Handling) — how failures cross each seam.
- [Domain invariants that are expensive to retrofit](Domain-Invariants) — the rules each repository enforces.
- [Bootstrap sequence, first frame and routing](Bootstrap-and-Routing) — the required provider overrides.


<details>
<summary>Sources (21 files at <code>a32e7f4</code>)</summary>

- [`docs/architecture/layers.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/layers.md)
- [`docs/architecture/README.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/README.md)
- [`import_analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/import_analysis_options.yaml)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/providers/app_database_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_database_provider.dart)
- [`lib/app/providers/repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)
- [`lib/app/providers/service_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/service_providers.dart)
- [`lib/data/repositories/category_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/category_repository.dart)
- [`lib/data/repositories/exchange_rate_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/exchange_rate_repository.dart)
- [`lib/data/repositories/transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart)
- [`lib/data/services/exchange_rate_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/exchange_rate_service.dart)
- [`lib/domain/use_cases/csv_export_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/csv_export_use_case.dart)
- [`lib/domain/use_cases/recurring_generation_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/recurring_generation_use_case.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_controller.dart)
- [`lib/ui/features/analysis/charts/view_models/selected_slice.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/selected_slice.dart)
- [`lib/ui/features/home/view_models/home_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_controller.dart)
- [`lib/ui/features/home/view_models/home_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_providers.dart)
- [`lib/ui/features/home/view_models/home_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_state.dart)
- [`lib/ui/features/home/views/home_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/home_screen.dart)
- [`PRD.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/PRD.md)
- [`test/unit/architecture/layer_boundaries_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/architecture/layer_boundaries_test.dart)

</details>

# Enforced layer boundaries and import rules

Ledgerly's three layers — **UI** (`lib/ui/`), **domain** (`lib/domain/`) and **data** (`lib/data/`), with `lib/app/` wiring them and `lib/core/` as shared helpers — are policed at the import level by exactly two artefacts: the regex rules in [`import_analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/import_analysis_options.yaml) at the repo root, and the Dart test [`test/unit/architecture/layer_boundaries_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/architecture/layer_boundaries_test.dart) that is the only reader of that file. [`analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/analysis_options.yaml) carries no layer rules at all — only `flutter_lints` and the `riverpod_lint` analyzer plugin — so a boundary violation surfaces in the architecture test, not as an analyzer lint.

In `.github/workflows/check.yml` the test job runs `flutter test test/unit/architecture/` as its own step named "Enforce layer boundaries", right after `flutter pub get --enforce-lockfile` and before the full `flutter test` run, so a boundary break fails fast rather than at the end of the suite. The separate analysis job's `dart analyze --fatal-infos` does not cover these rules. See [CI and release](CI-and-Release) and [Test strategy](Test-Strategy); the layer model itself is summarised in [Architecture overview](Architecture-Overview) and [State and providers](State-and-Providers).

## How one rule is evaluated

Every rule in `import_analysis_options.yaml` has the same shape; the key names are inherited from the retired `import_lint` 0.1.6 package.

| Key | Meaning |
|-----|---------|
| `search_file_path_reg_exp` | Matched against the repo-relative path of each `lib/**/*.dart` file, e.g. `lib/ui/features/home/views/home_screen.dart`. Generated `*.g.dart` / `*.freezed.dart` parts are skipped. |
| `not_allow_import_reg_exps` | Optional. Matched against **every** `import` *and* `export` URI in the matched file. |
| `ignore_import_reg_exps` | Optional. A URI matching one of these is never a violation, whichever list it also matched. |
| `not_allow_export_reg_exps` | Optional. Matched against `export` URIs only, on top of `not_allow_import_reg_exps`. |

A file may be matched by several rules, and any of them can fail it. The check is per directive:

1. The test reads only the *directive header* of each file (`library`, `import`, `export`, `part`, `part of` and annotations, up to the first declaration) with a hand-written cursor scanner — no analyzer, only the declared dev dependency `package:yaml`.
2. Each URI is normalised before matching: relative URIs are resolved against the file and rewritten to `package:ledgerly/...`, `dart:` / `package:` URIs are used as written, and `package:` URIs are path-normalised so `package:ledgerly/ui/../data/x.dart` cannot slip past a `^package:ledgerly/<layer>/` pattern.
3. Both branches of a conditional import (`'a.dart' if (dart.library.io) 'b.dart'`) are recorded, and the scanner notes whether each directive was an `import` or an `export`. `part` / `part of` are not dependency edges and are skipped.
4. A URI matching any `not_allow_import_reg_exps` entry (or, for exports, any `not_allow_export_reg_exps` entry) and no `ignore_import_reg_exps` entry is a violation.

The scanner also refuses to fail silently: after reading the header it re-scans the rest of the file for lines that look like `import` / `export` directives and reports a hard problem (`directive after the scanned header`) if it stopped early. That guard is what keeps a parser gap from turning into a false pass.

## The rule set

| Rule | Files it covers | What it permits |
|------|-----------------|-----------------|
| `widgets_forbid_data_internals` | Deny-by-default: every `lib/ui/` file **except** `ui/core/theme/` and the `*_controller.dart` / `*_providers.dart` files directly in a slice's or sub-slice's `view_models/` | Flutter, Riverpod, `ui/` files, `core/`, domain models, `app/providers/` value files. Bans as written: all of `data/`, all of `domain/` except `models/` (so use cases too), `drift`, `drift_flutter`, `path_provider`, `package_info_plus`, `dio`, `file_picker`, `file_selector`, `url_launcher`, `google_sign_in`, and the three app files `repository_providers.dart`, `service_providers.dart`, `app_database_provider.dart` |
| `controllers_forbid_db_and_services` | `lib/ui/features/{<feature>,<feature>/<sub-slice>}/view_models/*_controller.dart` and `*_providers.dart` | Repositories, use cases, domain models, `repository_providers.dart`. Bans `data/database/`, `data/services/`, `data/seed/`, the same Drift and platform-plugin patterns as the widget rule, `service_providers.dart`, `app_database_provider.dart` — and, via `not_allow_export_reg_exps`, any `export` of `data/repositories/` or `repository_providers.dart` |
| `use_cases_forbid_ui` | `lib/domain/` except `models/`, plus `lib/data/seed/` | Repositories, services, domain models, `core/`, and `data/database/app_database.dart` only (to run one `db.transaction`). Bans `ui/`, `app/`, every other file under `data/database/` (DAOs, tables), `drift`, and all platform/I/O plugins |
| `repositories_forbid_upstream` | `lib/data/repositories/` | Services, `data/database/`, domain models, `core/`. Bans `ui/`, `domain/` except `models/` (so no use cases), `app/` |
| `services_forbid_upstream_and_siblings` | `lib/data/services/` | External SDKs, `core/`, Dart records. Bans `data/repositories/`, `data/database/`, `data/models/` (a folder that no longer exists — kept as a tripwire), `ui/`, `domain/`, `app/` |
| `models_forbid_non_pure` | `lib/domain/models/` | Freezed models, `core/`. Bans `data/`, `domain/` outside `models/`, `ui/`, `app/`, `drift`, `drift_flutter` |
| `database_forbid_upstream` | `lib/data/database/` | Drift tables, DAOs, `AppDatabase`. Bans `data/services/`, `data/repositories/`, `ui/`, `domain/`, `app/` |
| `core_stays_pure` | `lib/core/` | Flutter/SDK packages, `core/` itself, and `domain/models/` via `ignore_import_reg_exps`. Bans `data/`, `ui/` (the theme included), `domain/` outside `models/`, `app/` |
| `theme_stays_pure` | `lib/ui/core/theme/` | Flutter/SDK, `core/`, its own folder, `domain/models/`. Bans `data/`, all other `ui/` files, `domain/` outside `models/`, `app/` |
| `app_forbids_platform_plugins` | `lib/app/` **except** `app/providers/service_providers.dart` | Anything else, including all `package:ledgerly/...` URIs. Bans `package_info_plus`, `path_provider`, `file_picker`, `file_selector`, `google_sign_in` |

Some consequences worth knowing before editing:

- **A new UI file is covered the moment it exists.** The widget and controller rules split `lib/ui/` between them by folder plus file-name suffix (the theme is the third UI rule, `theme_stays_pure`), and the coverage test forces the split to stay exclusive, so no rule list needs editing for new views, `*_state.dart` files, pure view-model helpers or `ui/core/widgets/`. To reach a repository from `lib/ui/`, a file must be named `*_controller.dart` or `*_providers.dart` and live directly in a slice's or sub-slice's `view_models/`; a `view_models/` folder nested under `views/` still lands in the widget rule.
- **`core/` may not import the theme.** The theme lives under `ui/core/theme/`, and data, domain and use cases all import `core/` freely, so a `core/` file reaching the theme would hand those layers a route into the UI. The `core_stays_pure` ban on `ui/` therefore names the theme explicitly.
- **Re-exports are closed off separately.** Each rule inspects only the directives in the file it matches, so a controller legitimately importing `repository_providers.dart` could `export` it and pass repositories to every widget that imports the controller. `not_allow_export_reg_exps` on the controller rule is what prevents that; the corresponding bans on services, the database and `service_providers.dart` are already covered by that rule's import list, and the widget rule bans all of them outright.
- **The app rule's plugin list is narrower than the UI lists.** `lib/app/` files other than `service_providers.dart` may not import `package_info_plus`, `path_provider`, `file_picker`, `file_selector` or `google_sign_in`; `dio` and `url_launcher` are not named there (they are named in both `ui/` rules). External I/O belongs in `data/services/` regardless.
- **`service_providers.dart` is the one app file allowed to build services from platform plugins**, which is why the `app_forbids_platform_plugins` path regex excludes it with a negative lookahead.

## Structural invariants the test also enforces

Beyond scanning directives, `layer_boundaries_test.dart` asserts properties of the rule file itself:

- **Every rule matches at least one `lib/` file.** A rule left behind by a folder move would otherwise check nothing.
- **Every `lib/` file matches at least one rule**, except `lib/main.dart`, `lib/app/providers/service_providers.dart` and the generated `lib/l10n/**` — these three are exempt in the test, not in the YAML. A new top-level folder under `lib/` fails until a rule covers it.
- **Every `lib/ui/` file matches exactly one rule**, so no UI file is judged only by the stricter of two overlapping rules by accident.
- **The pinned examples are real files.** The `rules in import_analysis_options.yaml` group runs each rule against representative paths (a screen, a state, a sub-slice's `*_providers.dart`, the theme, a model, a use case, the seed, a repository, a service, `AppDatabase`, `bootstrap.dart`, `app_update_provider.dart`) and first asserts that every one of those files exists, so loosening a rule fails a unit test even before a real `lib/` file breaks it.
- **The rule file is validated on load.** An unknown key inside a rule, a baseline entry that is not exactly `rule` / `file` / `import`, or a baseline entry naming an unknown rule throws `FormatException` instead of being ignored.

## The baseline only shrinks

Violations that predate enforcement are tolerated through `baseline:` in `import_analysis_options.yaml`. Each entry is a `rule | file | import` key, with `import` in the normalised `package:ledgerly/...` form. Two failure modes point the same way:

- a violation that is **not** in the baseline fails the run;
- a baseline entry that **no longer occurs** also fails ("stale baseline entry … delete the entry").

So entries can only be removed. The workflow is: fix the code, then delete the entry. Do not add entries for new code. If an entry shows the rule rather than the code is wrong, fix the rule (and the PRD table it mirrors) and delete the entry — that is how `core_stays_pure` came to allow domain models. The list is currently empty (`baseline: []`), which means every violation is a hard failure today.

## Where a new file may import from

```mermaid
flowchart TD
  view["ui views, states, view_models helpers, ui/core/widgets"] --> ownui["ui files: own controller and widgets"]
  view --> models["domain/models"]
  view --> core["core/"]
  view --> appvalues["app/providers value files"]
  ctrl["view_models *_controller.dart and *_providers.dart"] --> models
  ctrl --> usecases["domain/use_cases"]
  ctrl --> repos["data/repositories"]
  ctrl --> repoprov["app/providers/repository_providers.dart"]
  ctrl --> core
  usecases --> repos
  usecases --> services["data/services"]
  usecases --> appdb["data/database/app_database.dart"]
  repos --> services
  repos --> dball["data/database: AppDatabase and DAOs"]
  repos --> models
  services --> sdk["external SDKs and plugins"]
  theme["ui/core/theme"] --> core
  theme --> models
  core --> models
```

*Which import edges the rules allow, grouped by the kind of file being written; `core/` and `domain/models` are importable from every layer.*

Practical checklist for a file you are about to add:

- **View, widget, `*_state.dart`, pure helper, or anything in `ui/core/widgets/`.** The widget rule applies. Take state from a controller and call its commands; if you need a repository, do not reach for it — expose the call from the slice's `view_models/*_providers.dart`.
- **Controller or slice provider.** It must be `*_controller.dart` / `*_providers.dart` directly under `.../view_models/`. Repositories, use cases, models and `repository_providers.dart` are fine; `AppDatabase`, DAOs, services, `service_providers.dart` and platform plugins are not, and it must not re-export repositories.
- **Repository.** It may reach services and `data/database/`; it maps Drift rows to Freezed models. It may not touch use cases, so the coordination belongs in `lib/domain/use_cases/`.
- **Service.** External SDKs only, returning Dart records that repositories map. No peers, no models, no database.
- **Use case.** `lib/domain/use_cases/` — repositories plus, optionally, `AppDatabase` for a single transaction. Add one only when the work coordinates several repositories.
- **Helper in `core/`.** Pure, non-widget, no `data/`, no `ui/` (theme included), no `app/`; Flutter/SDK and `domain/models/` are fine.
- **Theme file.** `theme_stays_pure`: Flutter, `core/`, its own folder and `domain/models/` only.
- **`lib/app/` file.** Wiring only. Platform plugins belong behind a service, or behind a `core/` wrapper.

## Conventional escape hatches

Import rules cannot see what a file reaches *through a provider*, so the design provides three sanctioned ways to get at data without widening the rules:

1. **Slice-local `*_providers.dart` for one-off reads.** Feature and sub-slice `view_models/` folders co-locate read-only helper providers (`home/view_models/home_providers.dart`, `accounts/view_models/accounts_providers.dart`, `analysis/charts/view_models/charts_net_total_providers.dart` and others) — for example `txAccountLookupProvider` in `lib/ui/features/transactions/view_models/transactions_providers.dart`, which the account picker calls so the picker never touches the repository itself. These files sit under the controller rule, so they may read repositories, models and `repository_providers.dart`, but not `AppDatabase`, services or Drift. Because the file-name suffix and location decide which rule applies, renaming a file or moving it out of `view_models/` silently changes its rule — and if that breaks the file, the coverage invariants are the first thing to check.
2. **App-level read-only value providers in their own files.** `exchangeRatesProvider` (`lib/app/providers/exchange_rates_provider.dart`), `appVersionProvider` (`lib/app/providers/app_version_provider.dart`) and the app-update provider in `lib/app/providers/app_update_provider.dart` each live in their own file under `app/providers/` precisely because the widget rule bans `repository_providers.dart`, `service_providers.dart` and `app_database_provider.dart`. Widgets and controllers read `exchangeRatesProvider` or `appVersionProvider` instead of importing a repository, a service or a plugin. A new app-level value that widgets need should get its own file, not an addition to `repository_providers.dart`.
3. **`core/` wrappers for platform plugins.** `lib/core/utils/system_browser.dart` wraps `url_launcher` behind `defaultLaunch` and `openInSystemBrowser`, so callers get browser launching without importing a plugin the `ui/` rules forbid (`core_stays_pure` allows Flutter/SDK packages, and a `core/` wrapper is importable from everywhere). On the data side the same idea puts `package_info_plus` behind `lib/data/services/package_info_service.dart` and every database file path behind `lib/data/services/database_file_service.dart`, because `lib/app/` may not import `path_provider` and `lib/ui/` may not import `package_info_plus`. When a platform plugin is needed, wrap it and import the wrapper.

## Reading a failure

A failing run prints one line per problem: `file:line -> 'as written' (= package:ledgerly/…) violates <rule name>`, or `stale baseline entry …`, or one of the coverage messages. The rule name points straight at the block in `import_analysis_options.yaml`, whose comment states what the rule is meant to permit. Two rules of thumb: a violation is fixed in the code, not by extending a regex to accept the import; and if the rule genuinely disagrees with the PRD → Layer Boundaries table, fix both the rule and the table, then delete the stale baseline entry.

Background on why `import_lint` was dropped in favour of this test, and on the version pins the architectural test group relies on, is in [`docs/architecture/dependencies.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/dependencies.md); the layer and folder conventions are in [`docs/architecture/layers.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/layers.md).


<details>
<summary>Sources (11 files at <code>a32e7f4</code>)</summary>

- [`.github/workflows/check.yml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/.github/workflows/check.yml)
- [`analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/analysis_options.yaml)
- [`import_analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/import_analysis_options.yaml)
- [`lib/app/providers/app_version_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_version_provider.dart)
- [`lib/app/providers/exchange_rates_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/exchange_rates_provider.dart)
- [`lib/app/providers/service_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/service_providers.dart)
- [`lib/core/utils/system_browser.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/system_browser.dart)
- [`lib/data/services/package_info_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/package_info_service.dart)
- [`lib/ui/features/transactions/view_models/transactions_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transactions_providers.dart)
- [`pubspec.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/pubspec.yaml)
- [`test/unit/architecture/layer_boundaries_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/architecture/layer_boundaries_test.dart)

</details>

# Ledgerly wiki quickstart

Ledgerly is a local-first Flutter expense tracker for Android (iOS supported): no bank sync, no sign-in, no required cloud. Everything the user records lives in an on-device SQLite database; backup to the user's own Google Drive is optional and off by default.

**Stack:** Flutter + Riverpod codegen (`riverpod_annotation` / `riverpod_generator`) + Drift (schema v8) + Freezed + `go_router`. The project is codegen-heavy — `@riverpod`, `@freezed` and Drift tables each produce committed generated parts — and its layer boundaries are not a convention but a test: `test/unit/architecture/layer_boundaries_test.dart` scans every `lib/**/*.dart` import/export against the regex rules in `import_analysis_options.yaml`, and its known-violation `baseline:` may only shrink. CI runs that suite before the full test run.

## Where the truth lives

This wiki is a reading guide, not the spec. The repository wins, in this order:

1. [`PRD.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/PRD.md) — authoritative for architecture, schema, routing, layout, bootstrap order and dependencies.
2. [`docs/architecture/`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/README.md) — agent-facing summaries of the PRD by topic; when they conflict, `PRD.md` wins.
3. [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md) — quick reference (`CLAUDE.md` only imports it).
4. [`README.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/README.md) and the PRD's *Project Status* block can lag the tree. **Trust the checked-in code when they differ.**

## Start here

- **New to the codebase** → [Architecture overview and layer seams](Architecture-Overview), then [Enforced layer boundaries](Layer-Boundaries).
- **Before your first edit** → [Build, code generation and dependency hygiene](Build-and-Codegen).
- **Before your first pull request** → [CI, release and documentation site](CI-and-Release) and [Test strategy](Test-Strategy).

## Page hierarchy

**Architecture** — how the app is put together and what constrains a change.
[Overview](Architecture-Overview) ·
[Layer boundaries](Layer-Boundaries) ·
[Bootstrap and routing](Bootstrap-and-Routing) ·
[Data model and schema](Data-Model-and-Schema) ·
[State and providers](State-and-Providers) ·
[UI system](UI-System)

**Concepts** — cross-cutting rules that are expensive to retrofit.
[Domain invariants](Domain-Invariants) ·
[Error handling](Error-Handling) ·
[Internationalization](Internationalization) ·
[Money and currency](Money-and-Currency)

**Workflows** — the user-facing flows, end to end.
[Transaction entry](Transaction-Entry) ·
[Accounts and categories](Accounts-and-Categories) ·
[Analysis charts](Analysis-Charts) ·
[Recurring and pending](Recurring-and-Pending) ·
[CSV import and export](CSV-Import-Export) ·
[Settings and splash](Settings-and-Splash)

**Integrations** — the edges that talk to the outside world.
[Exchange rates](Exchange-Rates) ·
[Google Drive backup](Google-Drive-Backup) ·
[App update](App-Update)

**Operations and testing** — how changes are built, gated and verified.
[Build and codegen](Build-and-Codegen) ·
[CI and release](CI-and-Release) ·
[Test strategy](Test-Strategy)

## Which page to read for a change

| If you are… | Start with | Then read |
| --- | --- | --- |
| Adding a field to a transaction | [Data model and schema](Data-Model-and-Schema) — the table, the DAO layer, the migration and snapshot workflow | [Domain invariants](Domain-Invariants) (cross-device `uuid` vs local ids, repository-owned timestamps), [Transaction entry](Transaction-Entry) (the form's hydration paths), [Test strategy](Test-Strategy) (migration tests against committed snapshots) |
| Bumping the Drift schema version (v8 today) | [Data model and schema](Data-Model-and-Schema) | [Google Drive backup](Google-Drive-Backup) (restore compares the snapshot's `schema_version` with the app's, both directions), [Build and codegen](Build-and-Codegen) (`drift_dev schema` snapshots) |
| Adding a provider, controller or slice state | [State and providers](State-and-Providers) | [Layer boundaries](Layer-Boundaries) (which file may import what), [Build and codegen](Build-and-Codegen) (regenerate parts) |
| Adding a screen, a route or startup work | [Bootstrap and routing](Bootstrap-and-Routing) | [UI system](UI-System) (the 600dp breakpoint, adaptive dialogs and sheets, text-scale rules), [Test strategy](Test-Strategy) (test both sides of 600) |
| Adding or rewording an ARB string | [Internationalization](Internationalization) | [Build and codegen](Build-and-Codegen) (`lib/l10n/` is generated; never delete the `app_zh.arb` shim) |
| Changing how a failure is reported or logged | [Error handling](Error-Handling) | [State and providers](State-and-Providers) (sealed command outcomes vs `AsyncValue` reads) |
| Touching amounts, currencies or conversion | [Money and currency](Money-and-Currency) | [Exchange rates](Exchange-Rates), [Analysis charts](Analysis-Charts) |
| Working on backup or restore | [Google Drive backup and restore](Google-Drive-Backup) | [Bootstrap and routing](Bootstrap-and-Routing) (a staged restore is swapped in before `AppDatabase` is constructed) |
| Changing CSV import or export | [CSV import and export](CSV-Import-Export) | [Domain invariants](Domain-Invariants) (`uuid` identity and dedupe rules) |
| Changing charts, search or drill-down | [Analysis charts](Analysis-Charts) | [UI system](UI-System) (chart colour tokens), [State and providers](State-and-Providers) |
| Adjusting CI, release or the docs site | [CI and release](CI-and-Release) | [Build and codegen](Build-and-Codegen) |
| Working on recurring rules or pending approval | [Recurring and pending](Recurring-and-Pending) | [Transaction entry](Transaction-Entry), [Settings and splash](Settings-and-Splash) |
| Working on accounts, account types or categories | [Accounts and categories](Accounts-and-Categories) | [Domain invariants](Domain-Invariants) (immutable category `type`, `l10n_key` identity) |
| Working on settings, preferences or the splash gate | [Settings and splash](Settings-and-Splash) | [Bootstrap and routing](Bootstrap-and-Routing) |
| Working on the in-app update check | [App update](App-Update) | [CI and release](CI-and-Release) (how the APK assets are produced) |

## Rules that bite on every change

- **Regenerate after any edit to a file with a generated part** (`@freezed`, `@riverpod`, Drift) — `riverpod_generator` hashes the provider's source, so an edit that touches no annotation still leaves the committed `.g.dart` stale. Run `dart run build_runner build --delete-conflicting-outputs` and commit the result in the same commit. Details in [Build and codegen](Build-and-Codegen).
- **A new file's imports are a build failure, not a style nit.** Check the rules in [Enforced layer boundaries](Layer-Boundaries) before you write the import.
- **Localization is generated, not hand-edited.** Edit `l10n/*.arb`, then let `flutter pub get` regenerate `lib/l10n/`; see [Internationalization](Internationalization).
- **Financial data never reaches a log**, and the exchange-rate URL comes from `--dart-define=FOREX_API_URL`, never a literal; see [Error handling](Error-Handling) and [Exchange rates](Exchange-Rates).
- **New behaviour needs a test in the right layer folder**; the layout, harness and per-slice coverage map are in [Test strategy](Test-Strategy).


<details>
<summary>Sources (11 files at <code>a32e7f4</code>)</summary>

- [`.github/workflows/check.yml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/.github/workflows/check.yml)
- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md)
- [`docs/architecture/README.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/README.md)
- [`l10n.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/l10n.yaml)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)
- [`lib/data/repositories/backup_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/backup_repository.dart)
- [`lib/data/services/database_file_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/database_file_service.dart)
- [`pubspec.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/pubspec.yaml)
- [`README.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/README.md)
- [`test/unit/architecture/layer_boundaries_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/architecture/layer_boundaries_test.dart)

</details>

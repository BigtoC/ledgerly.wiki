---
type: overview
title: Ledgerly wiki quickstart
description: Entry point to the Ledgerly wiki — what the app is, the precedence of repository sources, the page hierarchy that also drives the published wiki's names and reading order, and which page to open for each common change.
tags: [quickstart, navigation, overview, ledgerly]
verified:
  - by: openwiki/0.10.0
    at: 2026-12-21T00:55:57.583Z
sources:
  - id: openwiki-source-3bbb0b89eb0466d15a8b3559
    resource: repo://.github/scripts/openwiki_to_github_wiki.mjs
  - id: openwiki-source-e05e3253cc972e8bd548b5cf
    resource: repo://.github/workflows/check.yml
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-0cc19bf766d62a5f4abafed4
    resource: repo://docs/architecture/README.md
  - id: openwiki-source-4ead7baa3b3e5396f0a6a07e
    resource: repo://l10n.yaml
  - id: openwiki-source-16298aee3ec71d24d3c6f48b
    resource: repo://lib/app/bootstrap.dart
  - id: openwiki-source-8d494e2fa43060b5fa3d874d
    resource: repo://lib/data/database/app_database.dart
  - id: openwiki-source-465955f6bcbeabaccdc73c73
    resource: repo://lib/data/repositories/backup_repository.dart
  - id: openwiki-source-37d2d5c24a1fd72109890cdc
    resource: repo://lib/data/services/database_file_service.dart
  - id: openwiki-source-429b743e157b356f0cca4982
    resource: repo://pubspec.yaml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-9150fa3c15b54477075cd9bc
    resource: repo://test/unit/architecture/layer_boundaries_test.dart
generated: { by: "openwiki/0.10.0", at: "2026-12-21T00:55:57.583Z" }
---

# Ledgerly wiki quickstart

Ledgerly is a local-first Flutter expense tracker for Android (iOS supported): no bank sync, no sign-in, no required cloud. Everything the user records lives in an on-device SQLite database; backup to the user's own Google Drive is optional and off by default.

**Stack:** Flutter + Riverpod codegen (`riverpod_annotation` / `riverpod_generator`) + Drift (schema v8) + Freezed + `go_router`. The project is codegen-heavy — `@riverpod`, `@freezed` and Drift tables each produce committed generated parts — and its layer boundaries are not a convention but a test: `test/unit/architecture/layer_boundaries_test.dart` scans every `lib/**/*.dart` import/export against the regex rules in `import_analysis_options.yaml`, and its known-violation `baseline:` may only shrink. CI runs that suite before the full test run.

## Where the truth lives

This wiki is a reading guide, not the spec. The repository wins, in this order:

1. [`PRD.md`](../PRD.md) — authoritative for architecture, schema, routing, layout, bootstrap order and dependencies.
2. [`docs/architecture/`](../docs/architecture/README.md) — agent-facing summaries of the PRD by topic; when they conflict, `PRD.md` wins.
3. [`AGENTS.md`](../AGENTS.md) — quick reference (`CLAUDE.md` only imports it). It ends with a managed `<!-- OPENWIKI:START -->` … `<!-- OPENWIKI:END -->` block that the OpenWiki Update workflow rewrites on every run and proposes as a pull request: that block is the only thing in this repository the wiki pipeline touches. The wiki pages themselves are generated on the wiki repository's `openwiki-source` and `master` branches, not in `openwiki/`, which is a gitignored clone; see [Wiki publishing](operations/wiki-publishing.md).
4. [`README.md`](../README.md) and the PRD's *Project Status* block can lag the tree. **Trust the checked-in code when they differ.** Where the README does carry contributor commands — the `Code wiki` section — they are the canonical ones, but the branch and the pipeline behind them are documented in [Wiki publishing](operations/wiki-publishing.md), not here.

### Reading the generated wiki locally

The wiki source is not checked in; it lives on the wiki repository's `openwiki-source` branch, which `.github/workflows/openwiki-update.yml` refreshes every Sunday at 22:00 UTC. If you want that source on your machine — to grep it, or to read it in the graph viewer — replicate the `Code wiki` section of [`README.md`](../README.md):

```bash
git clone -b openwiki-source https://github.com/BigtoC/ledgerly.wiki.git openwiki  # once
git -C openwiki pull                                # fetch the latest CI update
openwiki visualize                                  # graph + reader on 127.0.0.1:4321
```

`openwiki/` is gitignored, so this clone never enters a commit; `git -C openwiki pull` brings in the latest CI update, and `openwiki visualize` serves the page graph and a reader on `127.0.0.1:4321`. The static export form, what the weekly run does, and how the branches are published are all in [Wiki publishing](operations/wiki-publishing.md).

## Start here

- **New to the codebase** → [Architecture overview and layer seams](architecture/overview.md), then [Enforced layer boundaries](architecture/layer-boundaries.md).
- **Before your first edit** → [Build, code generation and dependency hygiene](operations/build-and-codegen.md).
- **Before your first pull request** → [CI, release and documentation site](operations/ci-and-release.md) and [Test strategy](testing/test-strategy.md).
- **Before editing a workflow, the wiki pipeline or an agent instruction file** → [OpenWiki publishing pipeline](operations/wiki-publishing.md).

## Page hierarchy

**Architecture** — how the app is put together and what constrains a change.
[Overview](architecture/overview.md) ·
[Layer boundaries](architecture/layer-boundaries.md) ·
[Bootstrap and routing](architecture/bootstrap-and-routing.md) ·
[Data model and schema](architecture/data-model-and-schema.md) ·
[State and providers](architecture/state-and-providers.md) ·
[UI system](architecture/ui-system.md)

**Concepts** — cross-cutting rules that are expensive to retrofit.
[Domain invariants](concepts/domain-invariants.md) ·
[Error handling](concepts/error-handling.md) ·
[Internationalization](concepts/internationalization.md) ·
[Money and currency](concepts/money-and-currency.md)

**Workflows** — the user-facing flows, end to end.
[Transaction entry](workflows/transaction-entry.md) ·
[Accounts and categories](workflows/accounts-and-categories.md) ·
[Analysis charts](workflows/analysis-charts.md) ·
[Recurring and pending](workflows/recurring-and-pending.md) ·
[CSV import and export](workflows/csv-import-export.md) ·
[Settings and splash](workflows/settings-and-splash.md)

**Integrations** — the edges that talk to the outside world.
[Exchange rates](integrations/exchange-rates.md) ·
[Google Drive backup](integrations/google-drive-backup.md) ·
[App update](integrations/app-update.md)

**Operations and testing** — how changes are built, gated, verified and published.
[Build and codegen](operations/build-and-codegen.md) ·
[CI and release](operations/ci-and-release.md) ·
[Wiki publishing](operations/wiki-publishing.md) ·
[Test strategy](testing/test-strategy.md)

**This section is an input to the publishing converter, not decoration.** `.github/scripts/openwiki_to_github_wiki.mjs` flattens the tree into flat wiki pages, deriving each published page name from the page's file path (`quickstart.md` becomes `Home`, a colliding or `Overview` basename gains its folders as a prefix), and takes the wiki's reading order from the links above: it collects every `folder/page.md` target between `## Page hierarchy` and the next `## ` heading and ranks sections and pages by the order they appear there, falling back to alphabetical order for anything it does not match. Renaming or moving a page therefore renames or deletes its published wiki page, and reordering these links reorders the published sidebar; keep the heading and the two-segment link form intact. Details in [Wiki publishing](operations/wiki-publishing.md).

## Which page to read for a change

| If you are… | Start with | Then read |
| --- | --- | --- |
| Adding a field to a transaction | [Data model and schema](architecture/data-model-and-schema.md) — the table, the DAO layer, the migration and snapshot workflow | [Domain invariants](concepts/domain-invariants.md) (cross-device `uuid` vs local ids, repository-owned timestamps), [Transaction entry](workflows/transaction-entry.md) (the form's hydration paths), [Test strategy](testing/test-strategy.md) (migration tests against committed snapshots) |
| Bumping the Drift schema version (v8 today) | [Data model and schema](architecture/data-model-and-schema.md) | [Google Drive backup](integrations/google-drive-backup.md) (restore compares the snapshot's `schema_version` with the app's, both directions), [Build and codegen](operations/build-and-codegen.md) (`drift_dev schema` snapshots) |
| Adding a provider, controller or slice state | [State and providers](architecture/state-and-providers.md) | [Layer boundaries](architecture/layer-boundaries.md) (which file may import what), [Build and codegen](operations/build-and-codegen.md) (regenerate parts) |
| Adding a screen, a route or startup work | [Bootstrap and routing](architecture/bootstrap-and-routing.md) | [UI system](architecture/ui-system.md) (the 600dp breakpoint, adaptive dialogs and sheets, text-scale rules), [Test strategy](testing/test-strategy.md) (test both sides of 600) |
| Adding or rewording an ARB string | [Internationalization](concepts/internationalization.md) | [Build and codegen](operations/build-and-codegen.md) (`lib/l10n/` is generated; never delete the `app_zh.arb` shim) |
| Changing how a failure is reported or logged | [Error handling](concepts/error-handling.md) | [State and providers](architecture/state-and-providers.md) (sealed command outcomes vs `AsyncValue` reads) |
| Touching amounts, currencies or conversion | [Money and currency](concepts/money-and-currency.md) | [Exchange rates](integrations/exchange-rates.md), [Analysis charts](workflows/analysis-charts.md) |
| Working on backup or restore | [Google Drive backup and restore](integrations/google-drive-backup.md) | [Bootstrap and routing](architecture/bootstrap-and-routing.md) (a staged restore is swapped in before `AppDatabase` is constructed) |
| Changing CSV import or export | [CSV import and export](workflows/csv-import-export.md) | [Domain invariants](concepts/domain-invariants.md) (`uuid` identity and dedupe rules) |
| Changing charts, search or drill-down | [Analysis charts](workflows/analysis-charts.md) | [UI system](architecture/ui-system.md) (chart colour tokens), [State and providers](architecture/state-and-providers.md) |
| Adjusting CI, release or the docs site | [CI and release](operations/ci-and-release.md) | [Build and codegen](operations/build-and-codegen.md) |
| Editing workflows, documentation automation or agent instruction files | [CI and release](operations/ci-and-release.md) — triggers, jobs and path filters | [Wiki publishing](operations/wiki-publishing.md) (the OpenWiki Update workflow, the page converter, the managed block in `AGENTS.md`) |
| Working on recurring rules or pending approval | [Recurring and pending](workflows/recurring-and-pending.md) | [Transaction entry](workflows/transaction-entry.md), [Settings and splash](workflows/settings-and-splash.md) |
| Working on accounts, account types or categories | [Accounts and categories](workflows/accounts-and-categories.md) | [Domain invariants](concepts/domain-invariants.md) (immutable category `type`, `l10n_key` identity) |
| Working on settings, preferences or the splash gate | [Settings and splash](workflows/settings-and-splash.md) | [Bootstrap and routing](architecture/bootstrap-and-routing.md) |
| Working on the in-app update check | [App update](integrations/app-update.md) | [CI and release](operations/ci-and-release.md) (how the APK assets are produced) |

## Rules that bite on every change

- **Regenerate after any edit to a file with a generated part** (`@freezed`, `@riverpod`, Drift) — `riverpod_generator` hashes the provider's source, so an edit that touches no annotation still leaves the committed `.g.dart` stale. Run `dart run build_runner build --delete-conflicting-outputs` and commit the result in the same commit. Details in [Build and codegen](operations/build-and-codegen.md).
- **A new file's imports are a build failure, not a style nit.** Check the rules in [Enforced layer boundaries](architecture/layer-boundaries.md) before you write the import.
- **Localization is generated, not hand-edited.** Edit `l10n/*.arb`, then let `flutter pub get` regenerate `lib/l10n/`; see [Internationalization](concepts/internationalization.md).
- **Financial data never reaches a log**, and the exchange-rate URL comes from `--dart-define=FOREX_API_URL`, never a literal; see [Error handling](concepts/error-handling.md) and [Exchange rates](integrations/exchange-rates.md).
- **New behaviour needs a test in the right layer folder**; the layout, harness and per-slice coverage map are in [Test strategy](testing/test-strategy.md).
- **Don't hand-edit the published wiki pages.** They live on the wiki repository's `master` branch and the converter overwrites and deletes them from the source tree on the next run, so change the source pages or the converter and let the pipeline publish; see [Wiki publishing](operations/wiki-publishing.md).

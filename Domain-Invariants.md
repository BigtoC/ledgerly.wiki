# Domain invariants that are expensive to retrofit

Each rule on this page is cheap to keep and expensive to add later, because honouring it retroactively means rewriting rows that already exist on users' devices — and, for the `uuid` and timestamp rules, in CSV exports and database backups that were made before the change. The same rules are summarised in [`docs/architecture/data-model.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/data-model.md), which is the short reference; this page records who enforces each one and what a violation actually does.

## Where the rules live

Every rule is enforced in a repository, never in a DAO and never in a widget. The DAOs are thin SQL wrappers that return Drift rows, and Drift data classes never leave the repository that owns them, so a write path that skips the repository skips the rules.

```mermaid
flowchart LR
  W["Widget"] --> C["Controller / slice"]
  C --> R["Repository: invariants enforced here"]
  R --> D["DAO: thin SQL wrapper, no rules"]
  D --> T[("SQLite table")]
```

The chain a write takes: widgets dispatch commands, controllers call a repository, the repository validates and maps to a Drift companion, the DAO issues the SQL.

Two consequences follow, and they explain most of the code shapes below:

- If a check is not in the repository, it does not exist. A UI that greys out an option is a courtesy, not an enforcement.
- Anything the database would usually do for you is either done by the repository or not at all. `transactions.created_at` / `updated_at` have no SQL default precisely so that the DAO cannot quietly produce a row without the repository's clock.

| Invariant | Enforced by | If violated |
|---|---|---|
| Money is integer minor units | `TransactionRepository`, `AccountRepository`, column types, `MoneyFormatter` at the UI edge | Inexact totals for 0- and 18-decimal currencies; every stored amount would need rescaling |
| Rate cache rows are scaled-e9 integers, forward-only | `ExchangeRateRepository` | Rates read as money, or flipped direction; a display bug becomes a wrong balance |
| Category `type` freezes after first use | `CategoryRepository.save` / `upsertSeeded` | Historical transactions silently change sign; every balance, chart and monthly total restates |
| Seeded rows are identified by `l10n_key` | `CategoryRepository`, `AccountTypeRepository`, migrations | A rename plus a locale switch duplicates the seed row or orphans references |
| Archive instead of delete | `CategoryRepository`, `AccountRepository` | Deleting a used row loses history or breaks under `PRAGMA foreign_keys = ON` |
| `created_at` / `updated_at` are repository-owned | `TransactionRepository.save` (`insertImported` is the one exception) | Rows whose times disagree with the source history; re-import detection stops matching |
| `uuid` is cross-device identity, `id` is local | `transactions` client default, `TransactionRepository` | Re-import on another device duplicates every row |
| Icons and colours are indirect | `icon_registry.dart`, `color_palette.dart`, repository contracts, golden test | A Flutter bump changes every glyph; reordering the palette remaps every user's colours |
| Merged migrations are never rewritten | `AppDatabase`, `drift_schemas/` snapshots | Installs already at the old version skip or half-apply the step |

## Money is integer minor units

`transactions.amount_minor_units`, `accounts.opening_balance_minor_units`, and the matching columns in `recurring_rules`, `pending_transactions` and `shopping_list_items.draft_amount_minor_units` are all `int`; the scaling factor is `currencies.decimals` (2 for USD, 0 for JPY, 18 for ETH). No repository signature takes or returns a `double`. The only `double` in the money path lives inside [`MoneyFormatter`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/money_formatter.dart), as the intermediate for `NumberFormat.currency`, and it is bypassed with a BigInt-based string path above 12 decimals so an 18-decimal token cannot drift by an ULP.

The related rule: `exchange_rates` rows hold a positive `rate_scaled_e9` integer (`round(rate × 10^9)`), keyed by `(base_currency, quote_currency)`, stored in one direction only (foreign → default). They are advisory display data — `ExchangeRateRepository` refuses anything outside `[1e-6, 1e6]` — and a rate is never persisted as a money value, so converting for display never rewrites an original `amount_minor_units` or `currency`.

Enforcement is partly structural (column types, `int`-only signatures) and partly a write-path pre-check: `TransactionRepository.save` and `insertImported` resolve the currency first and throw `CurrencyNotFoundException` rather than letting Drift surface an opaque `SqliteException`. Formatting rules and the conversion arithmetic are covered in [Money and currency](Money-and-Currency).

## Category `type` freezes after first use

`categories.type` is `TEXT` with a SQL `CHECK (type IN ('expense', 'income'))` — only two values exist, and `'transfer'` will not be added. A transaction has no type column; expense vs income is derived from its category, which is why the category's type has to stop moving once transactions exist.

`CategoryRepository.save` compares the incoming `type` against the stored row and throws `CategoryTypeLockedException` when they differ and the row has at least one referencing `transactions` row or shopping-list draft; the stored row is left untouched. `upsertSeeded` runs the same guard, so a seed re-run cannot flip a category that is already in use. A category with no references can still be flipped — the lock is on first use, not on creation.

What breaks: `categories.type` drives the sign in `AccountRepository.watchBalanceByCurrency` (expense subtracts, income adds) and the expense/income split in `watchDailyTotalsByType`, plus every chart and CSV `type` column. Flipping a used category would silently restate all of that history. The dependency is load-bearing enough that `watchBalanceByCurrency` deliberately leaves `categories` out of its `readsFrom` set — it assumes category `type` never changes after use. How users are supposed to work with this (create a new category instead) is in [Accounts and categories](Accounts-and-Categories).

## Seeded rows are identified by `l10n_key`, not by display name

`categories.l10n_key` and `account_types.l10n_key` are `UNIQUE` and nullable: a seeded row has one, a user-created row (or a category created by CSV import) has none. The key is the row's stable identity; the display name comes from l10n strings or from `custom_name`.

- `CategoryRepository.rename` writes only `custom_name`. Empty or whitespace-only input normalises to `null`, which reverts to the localised default.
- `CategoryRepository.save` refuses any change to the stored `l10n_key` with a generic `RepositoryException`. The only path that may write `l10n_key` is `upsertSeeded`, the seed's idempotent insert-or-update, and even that preserves an existing `custom_name`.
- Migrations key off it too: the v7 steps find the rows to add and retire by `l10n_key` (`category.investment`, `category.personal`), not by name.

What breaks: if seeded rows were matched by their visible label, a user rename followed by a locale switch would look like "no such category" and the seed would insert a duplicate, or leave transactions pointing at a row the seed no longer recognises. A rename must therefore never be expressed as a delete-plus-insert.

## Archive instead of delete

A category or account with history is archived, never removed. `archived` rows stay queryable (`watchAll(includeArchived: true)`) and keep every referencing transaction, recurring rule, shopping-list draft and pending row intact.

`CategoryRepository.delete` and `AccountRepository.delete` throw `CategoryInUseException` / `AccountInUseException` when a transaction, an active recurring rule or a shopping-list draft references the row. Categories have one extra rule: a row with a non-null `l10n_key` is refused outright, so a seeded category can never be hard-deleted even when nothing references it. Hard-delete is only for unused user-created rows.

`archive` has its own guard: it throws `CategoryHasRecurringRuleException` / `AccountHasRecurringRuleException` when an active recurring rule points at the row, because future occurrences would otherwise be generated against an archived row. Archiving is idempotent and never cascades to transactions.

```mermaid
flowchart TD
  A["delete(id) on a category or account"] --> B{"seeded row with an l10n_key"}
  B -- yes --> C["throw: seeded rows are archived, not deleted"]
  B -- no --> D{"referenced by a transaction, active recurring rule or shopping-list draft"}
  D -- yes --> E["throw CategoryInUseException or AccountInUseException"]
  D -- no --> F["hard-delete the row"]
```

Decision path inside `CategoryRepository.delete` and `AccountRepository.delete`.

One asymmetry is deliberate and easy to trip over: `isReferenced` is a cheap probe that counts transactions and active recurring rules but *not* shopping-list drafts. The draft guard exists only inside `delete`. Any UI that shows archive-versus-delete affordances must therefore still handle the exception thrown by `delete` rather than trusting `isReferenced` alone.

The v7 migration follows the same rule: it deletes the retired `category.personal` row only when nothing references it, and otherwise archives it.

## `uuid` is the cross-device identity; `id` is local

`transactions.uuid` is `TEXT NOT NULL UNIQUE`, a random v4 UUID. `id` — and every primary and foreign key in the schema — stays a local autoincrement integer that means nothing outside one install. Only `transactions` has a uuid.

- A Drift client default (`const Uuid().v4()`) assigns it on every insert path: the form, recurring approval, shopping-list conversion and import.
- `TransactionRepository.save` never writes it. `_toCompanion` has no `uuid` field, so an insert ignores any uuid the caller passed, and an edit keeps the stored one even when the caller rebuilds the model from a form with no uuid.
- `insertImported` is the one write path that accepts a uuid: it writes the given value and omits the column (letting the default fire) when the value is empty.
- The v8 upgrade added the column by rebuilding `transactions` and generating a SQL v4 UUID per existing row, because SQLite cannot add a `UNIQUE NOT NULL` column without a constant default.

The identity travels through CSV: [`encodeTransactionsCsv`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/transactions_csv.dart) writes the uuid in the `id` column, and import lower-cases and validates it. A row whose uuid is already stored is a duplicate regardless of what was edited since; rows without a usable uuid fall back to a multiset signature of `created_at` to the second, amount, currency and memo. Details of the round trip are in [CSV import and export](CSV-Import-Export).

Operational footgun: because the default is a Drift client default, a raw SQL `INSERT INTO transactions` — in a migration or a test fixture — must supply `uuid` itself. Skipping the repository but keeping the DAO also skips the timestamp rule below.

## Icons and colours are indirect

`categories.icon`, `account_types.icon` and `accounts.icon` are string keys; the `color` columns are integer indices. The concrete values are resolved at render time from two compile-time registries:

- [`icon_registry.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/icon_registry.dart) — `kIconRegistry` maps snake_case keys matching the `Icons.*` identifier (`'restaurant'`, `'local_cafe'`, …) to `IconData`. `iconForKey` falls back to `Icons.category` for an unknown, null or empty key and never throws. Every key sits in exactly one `IconGroup`, which fixes the icon picker's section order.
- [`color_palette.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/color_palette.dart) — `kCategoryColorPalette` is an **append-only** list of MD3 baseline colours; `CategoryPaletteIndex` names the ordinals so seed code never uses bare ints. `colorForIndex` clamps a negative or out-of-range index to `neutralVariant50` (grey) so a corrupt restore or a database written by a newer version still renders something.

The palette rules are absolute: append new colours at the end, never reorder, never remove, never insert in the middle, and add the matching `CategoryPaletteIndex` constant in the same change. A deprecated colour stays where it is and new seeds pick a different index. Nothing in the code enforces the ordering at runtime — it is a review rule backed by the golden test in [`test/unit/utils/color_palette_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/color_palette_test.dart), which freezes the first eleven hex values and fails the build if any of them move. `test/unit/utils/icon_registry_test.dart` is the matching contract for the seed keys and group membership.

What breaks: a raw `IconData` codepoint copied into the database is not stable across Flutter / Material updates, so a package bump can render the wrong glyph or nothing at all; a raw ARGB int cannot follow a palette or theme change and is equally fragile across Flutter updates. Both would also have to be migrated for every existing row. Keys and indices keep the rows portable across backup and restore, because a whole-file restore carries keys and indices only and the current code resolves them — with the fallbacks above for anything it does not recognise. Palette reordering would retroactively remap every user's category and account-type colours, and removing an entry would orphan existing rows.

## `created_at` / `updated_at` belong to the repository

`transactions.created_at` and `updated_at` are `NOT NULL` with no SQL default, and Drift does not populate them. The DAO stays stateless so that every write passes through `TransactionRepository`, whose constructor takes an optional `clock` (defaulting to `DateTime.now`) — which is how tests freeze time and assert on both columns.

- **Insert** (`save` with `id == 0`): `created_at` and `updated_at` are both the same clock reading.
- **Update**: `updated_at` is refreshed to the clock; `created_at` is taken from the stored row, so a caller that passes a mangled `createdAt` cannot rewrite history.
- **The one documented exception — CSV import.** `TransactionRepository.insertImported` keeps each row's `created_at` as the source file's Recorded At (for a Ledgerly export, its `created_at` column) and stamps a single clock reading, taken once, as `updated_at` for the whole call. In the same call it forces `amount_formula` to `null`, omits `id` so ids follow list order, writes a supplied uuid (or lets the default fire when empty), pre-checks every currency code and throws `CurrencyNotFoundException` before writing anything, and inserts the batch in one transaction (a savepoint when the caller already holds one) so a failure leaves no rows.

The exception is safe because `created_at` is never edited afterwards: it is the identity half of the import signature, so an imported row keeps the exact value a later re-import compares against. That is also why the import deduplication can bound its scan by the file's recorded-at range.

What breaks: a SQL default or a repository-less write produces rows whose times disagree with the history they describe, and an update that overwrites `created_at` destroys the dedup anchor. Retrofitting either means back-filling timestamps from CSV exports that may no longer exist.

## The 10,000-row render cap is an accepted limit

MVP renders up to **10,000 transactions** through Drift streams and lazy list builders (`ListView.builder` / slivers). Past that, scroll smoothness degrades because the whole list is held in memory even though widgets render lazily. This is a documented, deliberate limit: do not add pagination preemptively, and do not claim the app scales past it either.

Where it shows up in the current code:

- The transaction surfaces are bounded by time rather than by a row limit. `watchByDay` and `watchDaysWithActivity` (bounded to the 365 most recent active days) replaced any whole-table `watchAll`, so the Home list never streams the table.
- Chart drill-down queries carry no explicit row cap and rely on the policy, as the drill-down design spec states; `getInDateRange` is documented as not capped because the CSV export reads the whole range.
- `ShoppingListDao.watchAll` still defaults to a `limit` of 10,000, citing the same cap.

The planned path is cursor pagination in `TransactionRepository.watchPage(cursor, limit)` in Phase 2, and a cold-storage archive tied to CSV export and cloud backup in Phase 3. A change that streams the whole `transactions` table into memory is the violation to watch for; the fix is a narrower date range, not premature pagination.

## Merged migrations are never rewritten

`AppDatabase` is at schema version **8**, with one committed snapshot per version in `drift_schemas/`. `onUpgrade` is a chain of `if (from < N)` steps, so a database at any older version walks every remaining step in order. A merged migration is never edited in place — the correction is a new version, plus a new snapshot and new migration tests, because installs already at the old version will never run the edited step.

The invariants above constrain what those steps may do: v7 adds and retires seeded categories by `l10n_key` and archives anything still referenced; v8 rebuilds `transactions` to add the unique `uuid`. Migration tests run `onUpgrade` against every committed snapshot on both empty and seeded databases; see [`docs/architecture/testing.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/testing.md) for the v9 procedure, and [Drift database, tables and migrations](Data-Model-and-Schema) for the schema itself.

## Checklist for a change that touches the schema or a repository

1. New rule? Put the check in the repository and give it a typed exception; leave the DAO stateless.
2. Adding a column? Bump the schema version, dump a new snapshot, extend the migration tests — do not edit a merged step.
3. New colour or icon? Append to the palette / registry, add the `CategoryPaletteIndex` constant, and place the icon key in exactly one `IconGroup`. Never reorder or remove.
4. Renaming a seeded row? Write `custom_name`; never touch `l10n_key`, never delete-and-reinsert.
5. Removing a row that has history? Archive it, and handle the in-use exception on the delete path regardless of what `isReferenced` said.
6. Writing `transactions` outside `TransactionRepository` (raw SQL in a migration or fixture)? Supply `uuid`, `created_at` and `updated_at` yourself — no default will.
7. Rendering more transactions? Narrow the date range. The 10,000-row cap stands until `watchPage` lands.


<details>
<summary>Sources (20 files at <code>a32e7f4</code>)</summary>

- [`docs/architecture/data-model.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/data-model.md)
- [`docs/architecture/testing.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/testing.md)
- [`lib/core/utils/color_palette.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/color_palette.dart)
- [`lib/core/utils/icon_registry.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/icon_registry.dart)
- [`lib/core/utils/money_formatter.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/money_formatter.dart)
- [`lib/core/utils/transactions_csv.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/transactions_csv.dart)
- [`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)
- [`lib/data/database/daos/shopping_list_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/shopping_list_dao.dart)
- [`lib/data/database/daos/transaction_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/transaction_dao.dart)
- [`lib/data/database/tables/accounts_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/accounts_table.dart)
- [`lib/data/database/tables/transactions_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/transactions_table.dart)
- [`lib/data/repositories/account_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_repository.dart)
- [`lib/data/repositories/account_type_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_type_repository.dart)
- [`lib/data/repositories/category_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/category_repository.dart)
- [`lib/data/repositories/exchange_rate_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/exchange_rate_repository.dart)
- [`lib/data/repositories/transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart)
- [`lib/domain/use_cases/csv_import_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/csv_import_use_case.dart)
- [`test/unit/repositories/category_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/category_repository_test.dart)
- [`test/unit/repositories/transaction_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/transaction_repository_test.dart)
- [`test/unit/utils/color_palette_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/color_palette_test.dart)

</details>

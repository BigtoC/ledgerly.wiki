# Drift database, tables and migrations

Everything Ledgerly persists lives in one SQLite file opened through a single Drift database, `AppDatabase` ([`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)). Ten tables sit behind ten DAOs. The DAOs are deliberately thin SQL wrappers that return Drift rows; every business rule — category type-lock, archive-instead-of-delete, `created_at` / `updated_at` population, JSON encoding of preferences, the all-or-nothing draft amount pair — is enforced one layer up in the repository, and the rules themselves are catalogued in [Domain invariants](Domain-Invariants) and [Money and currency](Money-and-Currency).

Schema version is **8**, with one committed snapshot per version in `drift_schemas/`. A merged migration is never rewritten in place.

## `AppDatabase` wiring

```dart
@DriftDatabase(
  tables: [ /* Currencies, Transactions, Categories, AccountTypes, Accounts,
               UserPreferences, ShoppingListItems, RecurringRules,
               PendingTransactions, ExchangeRates */ ],
  daos: [ /* one DAO per table */ ],
)
class AppDatabase(super.executor) extends _$AppDatabase {
  @override
  int get schemaVersion => 8;
```

- **The constructor takes a `QueryExecutor`, not a path.** Tests pass `NativeDatabase.memory()` (via `newTestAppDatabase()` in [`test/unit/repositories/_harness/test_app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/_harness/test_app_database.dart)); production goes through `bootstrap()` in [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart), which wraps `driftDatabase(name: 'ledgerly', native: DriftNativeOptions(databasePath: files.databasePath))`. `AppDatabase` itself never references `drift_flutter`, and opening the database is also the step that runs migrations after a staged backup restore.
- **Codegen is committed.** `part 'app_database.g.dart'` is produced by `dart run build_runner build --delete-conflicting-outputs` and checked in; it exposes the typed tables plus one accessor per DAO (`db.transactionDao`, `db.categoryDao`, …). See [Build and codegen](Build-and-Codegen).
- **`beforeOpen` runs `PRAGMA foreign_keys = ON`.** SQLite defaults foreign-key enforcement off per connection, so without this every `.references(...)` in the table files would be decorative and FK-integrity tests would pass silently.
- **`onCreate` / `onUpgrade` share one migration body.** `onCreate` calls `m.createAll()` and then adds the partial UNIQUE index imperatively; `onUpgrade` runs a series of `if (from < N)` guards, so a database at any older version walks every remaining step in order without per-version branching.

## Entity relationships

```mermaid
erDiagram
    CURRENCIES ||--o{ ACCOUNTS : "denominates"
    CURRENCIES ||--o{ ACCOUNT_TYPES : "default currency"
    CURRENCIES ||--o{ TRANSACTIONS : "denominates"
    CURRENCIES ||--o{ PENDING_TRANSACTIONS : "denominates"
    CURRENCIES ||--o{ RECURRING_RULES : "denominates"
    CURRENCIES ||--o{ SHOPPING_LIST_ITEMS : "draft currency"
    CURRENCIES ||--o{ EXCHANGE_RATES : "base currency"
    CURRENCIES ||--o{ EXCHANGE_RATES : "quote currency"
    ACCOUNT_TYPES ||--o{ ACCOUNTS : "types"
    CATEGORIES ||--o{ TRANSACTIONS : "classifies"
    ACCOUNTS ||--o{ TRANSACTIONS : "holds"
    CATEGORIES ||--o{ RECURRING_RULES : "classifies"
    ACCOUNTS ||--o{ RECURRING_RULES : "targets"
    CATEGORIES ||--o{ PENDING_TRANSACTIONS : "classifies"
    ACCOUNTS ||--o{ PENDING_TRANSACTIONS : "targets"
    RECURRING_RULES ||--o{ PENDING_TRANSACTIONS : "generates"
    CATEGORIES ||--o{ SHOPPING_LIST_ITEMS : "classifies"
    ACCOUNTS ||--o{ SHOPPING_LIST_ITEMS : "targets"

    CURRENCIES {
        text code PK
        int decimals
        text symbol
        text name_l10n_key
        text custom_name
        bool is_token
        int sort_order
    }
    TRANSACTIONS {
        int id PK
        text uuid UK
        int amount_minor_units
        text currency FK
        int category_id FK
        int account_id FK
        text memo
        text amount_formula
        datetime date
        datetime created_at
        datetime updated_at
    }
    CATEGORIES {
        int id PK
        text l10n_key UK
        text custom_name
        text icon
        int color
        text type
        int sort_order
        bool is_archived
    }
    ACCOUNT_TYPES {
        int id PK
        text l10n_key UK
        text custom_name
        text default_currency FK
        text icon
        int color
        int sort_order
        bool is_archived
    }
    ACCOUNTS {
        int id PK
        text name
        int account_type_id FK
        text currency FK
        int opening_balance_minor_units
        text icon
        int color
        int sort_order
        bool is_archived
    }
    RECURRING_RULES {
        int id PK
        text name
        int amount_minor_units
        text currency FK
        int category_id FK
        int account_id FK
        text memo
        text frequency
        int day_of_week
        int day_of_month
        int month_of_year
        bool is_active
        bool is_archived
        datetime next_due_date
        text last_error
        datetime last_error_at
    }
    PENDING_TRANSACTIONS {
        int id PK
        text source
        int amount_minor_units
        text currency FK
        int category_id FK
        int account_id FK
        text memo
        datetime date
        datetime fetched_at
        text tx_hash UK
        int recurring_rule_id FK
    }
    SHOPPING_LIST_ITEMS {
        int id PK
        int category_id FK
        int account_id FK
        text memo
        int draft_amount_minor_units
        text draft_currency_code FK
        datetime draft_date
        datetime created_at
        datetime updated_at
    }
    EXCHANGE_RATES {
        int id PK
        text base_currency FK
        text quote_currency FK
        int rate_scaled_e9
        datetime fetched_at
    }
    USER_PREFERENCES {
        text key PK
        text value
    }
```

Entity relationships: `currencies` is the reference table for every money column; `transactions` is the hub (currencies + categories + accounts) and `pending_transactions` is the universal staging table, which additionally points at the `recurring_rules` row that generated it. `user_preferences` stands alone as a key/value store.

`USER_PREFERENCES` has no foreign keys, and `PENDING_TRANSACTIONS.category_id` and `PENDING_TRANSACTIONS.recurring_rule_id` are the only nullable foreign keys — a blockchain-sourced pending row has no rule, and a recurring occurrence can arrive with no category chosen yet. Approve/skip semantics and the type-lock and archive rules are covered in [Domain invariants](Domain-Invariants); the amount scaling rules in [Money and currency](Money-and-Currency).

## The ten tables

| Table | Role | Constraints worth knowing |
|---|---|---|
| `currencies` | Currency and token catalogue, PK `code` | `decimals` is the single source of truth for minor-unit scaling; `is_token` flags Phase-2 tokens; seeded rows carry `name_l10n_key`, renames write `custom_name` |
| `transactions` | The ledger itself | No `type` column — expense/income is derived from the linked category; `uuid` NOT NULL UNIQUE; `created_at` / `updated_at` NOT NULL and repository-populated; indexes on `date`, `account_id`, `category_id` |
| `categories` | Expense/income categories | `l10n_key` nullable UNIQUE (NULL for custom rows); `type` TEXT with a SQL `CHECK (type IN ('expense', 'income'))`; `icon` is a registry key string, `color` an index into the append-only palette |
| `account_types` | First-class replacement for the old `accounts.type` enum | `l10n_key` nullable UNIQUE; nullable `default_currency` FK feeding the new-account default-currency chain; index `accounts_account_type_idx` lives on `accounts` |
| `accounts` | Money containers | `opening_balance_minor_units` defaults to 0; **no** stored current balance — tracked balance is derived; `icon` / `color` follow the same indirection as categories |
| `user_preferences` | Key/value store, PK `key` | `value` is always a JSON-encoded string, including scalars; no key registry at the database layer |
| `shopping_list_items` | Draft transaction intents | `draft_amount_minor_units` / `draft_currency_code` are nullable as a pair; the both-or-neither invariant is enforced in the repository, not the DDL |
| `recurring_rules` | User-defined generation rules | Denormalized `next_due_date` for one-index due lookup; `last_error` / `last_error_at` surface the most recent generation failure; indexes `idx_recurring_active_due`, `idx_recurring_archived` |
| `pending_transactions` | Universal staging table for blockchain and recurring sources | Discriminated by `source`; shared columns always populated, source-specific columns nullable; `tx_hash` nullable UNIQUE; indexes `idx_pending_source`, `idx_pending_account`, plus the imperative partial unique index |
| `exchange_rates` | Advisory rate cache | `rate_scaled_e9` = `round(rate × 10^9)` with `CHECK(rate_scaled_e9 > 0) NOT NULL`; UNIQUE index `idx_exchange_rates_pair` on `(base_currency, quote_currency)`; forward rates only |

Two structural facts drive most of the schema:

- **Money columns are integer minor units everywhere.** `amount_minor_units`, `opening_balance_minor_units`, `draft_amount_minor_units`, and `rate_scaled_e9` are `INTEGER`; the scaling factor is never duplicated onto a row and is always recovered from `currencies.decimals`. Formatting to a decimal string happens at the UI boundary only.
- **`transactions.uuid` is the cross-device identity, `id` is local.** The column carries `text().clientDefault(() => const Uuid().v4()).unique()`, so every Drift insert path gets a fresh v4 UUID and `replace` (which applies SQL defaults only) never rewrites it. Only `transactions` has one; primary and foreign keys stay integers.

Icons and colors are indirect for a reason: `icon` is a string key resolved through `core/utils/icon_registry.dart` and `color` is an index into the append-only `core/utils/color_palette.dart`, so neither raw `IconData` symbols nor ARGB integers are ever persisted.

## What DAOs own, and what they do not

Each DAO is a `@DriftAccessor` over exactly one table with a `part`-generated mixin, and each carries a comment stating the boundary explicitly: *business rules live in the repository; this DAO returns Drift rows only*. That is why no DAO populates timestamps, checks invariants, or deletes defensively — it instead exposes the cheap aggregate a repository needs to make the decision.

| DAO | Table | Surface |
|---|---|---|
| `CurrencyDao` | `currencies` | `watchAll` (ordered `sort_order` NULLs last, then `code`), `findByCode`, `findByCodes`, `insert`, `updateRow` — no delete path |
| `CategoryDao` | `categories` | `watchAll({includeArchived, type})`, `findById`, `findByL10nKey` (seed idempotency), `insert`, `updateRow`, `deleteById`, `archiveById`, `updateSortOrder` |
| `AccountTypeDao` | `account_types` | `watchAll`, `findById`, `findByL10nKey`, `insert`, `updateRow`, `archive`, `deleteById`, `hasReferencingAccounts` (a `SELECT EXISTS` that answers the archive-vs-delete question without materialising rows) |
| `AccountDao` | `accounts` | `watchAll`, `findById`, `insert`, `updateRow`, `deleteById`, `archiveById` |
| `UserPreferencesDao` | `user_preferences` | `watch(key)`, `read(key)`, `write(key, value)` via `insertOnConflictUpdate`; stays agnostic about JSON |
| `ShoppingListDao` | `shopping_list_items` | `watchAll(limit: 10000)`, `watchCount`, `findById`, `insert`, `updateRow`, `deleteById`, `countByAccount`, `countByCategory` |
| `RecurringRuleDao` | `recurring_rules` | `watchActive` (active first, then `next_due_date`, then name), `findDue(today)`, `findById`, `countActiveByAccount`, `countActiveByCategory`, `insert`, `updateRow`, `archiveById` (also clears `is_active`), `setActive`, `updateNextDueDate` |
| `PendingTransactionDao` | `pending_transactions` | `existsForRuleAndDate` (generation idempotency fast path), `insert`, `countByRecurringRule`, `watchAll`, `findById`, `rejectRow` |
| `ExchangeRateDao` | `exchange_rates` | `watchAll`, `upsertAll` (`insertOrReplace` against the unique pair index), `distinctCurrenciesAcrossAllTables` |
| `TransactionDao` | `transactions` | See below — by far the largest surface |

Two details in that table carry weight beyond the DAO itself:

- `ShoppingListDao.watchAll` defaults to a **10,000-row limit** — the documented MVP pagination cap, which is why the API takes a `limit` rather than paging.
- `PendingTransactionDao.watchAll` is filtered to `source = 'recurring'` and LEFT JOINs `accounts` and `categories` purely so the stream re-emits when a referenced account or category is renamed; blockchain rows are deferred to Phase 2, when the filter is dropped or replaced.

## `TransactionDao`'s query surface

`TransactionDao` ([`lib/data/database/daos/transaction_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/transaction_dao.dart)) is the only DAO with a substantial query API. Its methods fall into four families.

**Reactive readers for lists and search**

- `watchInDateRange(start, end)` — half-open `[start, end)`, ordered `date DESC, id DESC`.
- `watchDistinctActivityDays({limit = 365})` — distinct local midnights via `date(date, 'localtime')`, newest first, backed by `selectOnly(..., distinct: true)`.
- `watchByMemo(query)` — case-insensitive substring match on the memo. An empty or whitespace-only query short-circuits to an empty list, because `LIKE '%%'` would otherwise dump every memoed row on a broken deep link.
- `getInDateRange(start, end)`, `findById(id)` — one-shot reads.
- `getDateBounds()` / `watchDateBounds()` — `MIN(date)` / `MAX(date)` as a record, `null` when the table is empty; the watch variant re-emits when the earliest or latest row is added or removed.

**The chart and analysis aggregates**

`watchCategoryTotalsInRange`, `watchAccountTotalsInRange`, `watchCurrencyTotalsInRange`, `watchChartRowsInRange`, and `watchTransactionRowsForSliceInRange` all answer "transactions in `[start, end)` whose *category* has type X", optionally narrowed by `categoryId`, `accountId`, or `currencyCode`. The first four are built on one private helper, `_watchInRangeByType`, which composes a `SELECT … FROM transactions t JOIN categories c ON c.id = t.category_id WHERE …` string, appends one `AND` predicate per non-null filter, and passes `readsFrom: {transactions, categories}` so the stream stays reactive. That join is unavoidable: `transactions` has no `type` column, so expense/income only exists on the category. The aggregate variants emit one row per `(dimension, currency)` pair so the repository can convert currencies before regrouping into final chart slices; see [Analysis charts](Analysis-Charts).

**Memo suggestions**

`watchRecentMemosByCategory` uses a raw window query: `ROW_NUMBER() OVER (PARTITION BY m ORDER BY updated_at DESC, id DESC)` over memos trimmed with the same whitespace set as Dart's `String.trim` (a single-argument `TRIM` only strips U+0020). Each surviving memo carries the `account_id` of its own latest row — a plain `MAX(updated_at), MAX(id)` would take the id tiebreak from a different row. Ordering is by `updated_at`, not by the transaction `date`, so a backfilled entry typed just now ranks first.

**Import support and guards**

- `getImportSignatureRows({start, endInclusive, afterId, limit})` returns `(id, uuid, created_at, amount_minor_units, currency, memo)` for rows with `id > afterId`, in `id` order. It selects only those columns because duplicate detection compares nothing else and the date range can span years; callers page by passing the last `id`, which keeps each page one primary-key range scan.
- `countByCategory` / `countByAccount` feed the repository's category type-lock and account archive-vs-delete decisions.
- `insert`, `insertBatch` (a single batch so ids ascend with the list, used by CSV import), `updateRow` (`replace` by PK), `deleteById`.

## Schema history: what each version added

| Version | Change |
|---|---|
| 1 | Six base tables: `currencies`, `categories`, `account_types`, `accounts`, `transactions`, `user_preferences` |
| 2 | `currencies.custom_name` added (nullable) |
| 3 | `shopping_list_items` plus its account and category indexes |
| 4 | `recurring_rules` and `pending_transactions`, their four indexes, and the partial UNIQUE index `idx_pending_recurring_unique_partial` |
| 5 | `exchange_rates` plus the unique pair index `idx_exchange_rates_pair` |
| 6 | Nullable `transactions.amount_formula` |
| 7 | Data-only: backfill the seeded `category.investment` row and retire `category.personal` |
| 8 | `transactions.uuid` (NOT NULL UNIQUE), added by rebuilding the table |

**v4** creates `recurring_rules` *before* `pending_transactions`, because the latter's `recurring_rule_id` foreign key needs its target. The partial index is declared imperatively:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS idx_pending_recurring_unique_partial
ON pending_transactions(recurring_rule_id, date)
WHERE source = 'recurring' AND recurring_rule_id IS NOT NULL
```

Drift cannot express the `WHERE` clause declaratively, so `_addRecurringPartialUniqueIndex()` is called from both `onCreate` and the `from < 4` branch, and its `IF NOT EXISTS` makes re-running harmless.

**v7** is the only pure data migration, and both steps are written to be idempotent. `_backfillInvestmentCategory()` inserts `category.investment` (icon `trending_up`, color index 9 = yellow80, expense, `sort_order` = `MAX(sort_order) + 1`) only `WHERE NOT EXISTS` a row with that `l10n_key`, so an install that already archived it keeps it archived and user ordering is preserved. `_retirePersonalCategory()` deletes `category.personal` only when no `transactions`, `recurring_rules`, `shopping_list_items`, or `pending_transactions` row references it, and then archives any surviving row — archive-instead-of-delete applied to a seeded row.

**v8** cannot use `addColumn`: SQLite will not add a `UNIQUE NOT NULL` column without a constant default. The step rebuilds the table with Drift's `alterTable(TableMigration(transactions, newColumns: [transactions.uuid], columnTransformer: {transactions.uuid: _sqlUuidV4}))`, where `_sqlUuidV4` is a `CustomExpression<String>` that assembles a lower-case v4 UUID in SQL (`randomblob` chunks, version nibble `4`, variant nibble drawn from `89ab`). Drift disables foreign keys for the rebuild and restores them afterwards, and the table's three indexes are re-created — the migration test asserts exactly that.

## Snapshots and the v9 workflow

`drift_schemas/` holds one committed JSON snapshot per schema version, `drift_schema_v1.json` … `drift_schema_v8.json`. Each is a serialized description of the schema's entities, columns, constraints, defaults and indexes, produced by:

```bash
dart run drift_dev schema dump lib/data/database/app_database.dart drift_schemas/
```

Run it after every `schemaVersion` bump, and commit the new file. The snapshot is what lets the migration tests materialise a database *as it was* at each version and then run the live `onUpgrade` against it.

**The rule: a merged migration is never rewritten in place.** Once a version has shipped, its snapshot and its `onUpgrade` step are history — corrections land in a new version.

Adding v9 therefore means:

1. Bump `schemaVersion` to 9 and add an `if (from < 9) { … }` branch to `onUpgrade` (plus the `onCreate` path if the change adds anything `createAll()` does not cover, as with a partial index).
2. Dump the new snapshot: `dart run drift_dev schema dump lib/data/database/app_database.dart drift_schemas/`, producing `drift_schema_v9.json`.
3. Regenerate the test helpers: `dart run drift_dev schema generate drift_schemas/ test/unit/repositories/_harness/generated/`, which refreshes `schema.dart` (`GeneratedHelper`) and adds `schema_v9.dart` (`DatabaseAtV9`).
4. Extend [`test/unit/repositories/migration_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/migration_test.dart) with a `v9 snapshot` group, and update the hard-coded version expectations.

Note that `drift_schemas/README.md` still describes the Phase-2 plan of bumping to `schemaVersion = 2`; that paragraph is historical, and the file listing is the authority on the current version.

## The migration test harness

`test/unit/repositories/migration_test.dart` covers every committed snapshot (v1–v8) against `SchemaVerifier` and the generated `GeneratedHelper`, which maps a version to the corresponding `DatabaseAtVN`. Its first-line defenses are:

- **Version / snapshot parity** — asserts `db.schemaVersion == 8` *and* that `GeneratedHelper.versions.last` equals it, so a bump without a dump, or a dump without regenerating helpers, fails loudly.
- **Upgrade-from-everything loop** — for every committed version except the live one, `startAt(from)` materialises that DDL into a real database, `migrateAndValidate(db, db.schemaVersion)` runs the live migration, and the test then asserts `PRAGMA foreign_keys` still returns 1. That last check catches a table-rebuild migration that forgets to re-enable the pragma.
- **Seed open** — runs the full first-run seed against the live `AppDatabase` and calls `validateDatabaseSchema()`, which diffs the live schema against the generated expectation.

Per-version groups then assert the semantic outcome, not just "no throw": rows survive v1→current; the partial UNIQUE index rejects a duplicate `(recurring_rule_id, date)` after v3→v4 while the first insert succeeds; `exchange_rates` FK and `CHECK(rate_scaled_e9 > 0)` fail as expected after v4→v5; a v5 transaction reads back with `amount_formula == null` after v5→v6; v6→v7 appends `category.investment` at `MAX(sort_order)+1` and leaves an existing row untouched, and deletes an unused `category.personal` while archiving one referenced by a transaction *or* a shopping-list draft; v6→v8 gives all three pre-existing transactions distinct v4 UUIDs, leaves the three indexes in place, and keeps FKs on.

### The v8 trap

Because `transactions.uuid` is a Drift **client default**, it fires only on inserts that go through Drift's client. A test that seeds `transactions` with raw SQL against the live schema must supply `uuid` itself or the insert fails the NOT NULL constraint — which is why every repository test fixture writes something like:

```sql
INSERT INTO transactions (uuid, id, amount_minor_units, currency,
  category_id, account_id, date, created_at, updated_at)
VALUES (hex(randomblob(16)), ?, ?, ?, ?, 1, ?, ?, ?)
```

The generated UUIDs in raw fixtures need not be valid v4 strings, only unique; the `uuidV4` pattern in the shared harness is used where the value is actually asserted. The raw inserts inside the *migration* tests target pre-v8 snapshot databases (`DatabaseAtV6`, `DatabaseAtV7`), where the column does not yet exist, so they are unaffected.

## Related pages

- [Domain invariants](Domain-Invariants) — the rules the schema exists to protect
- [Money and currency](Money-and-Currency) — minor units and scaling
- [Build and codegen](Build-and-Codegen) — `build_runner` and the snapshot commands
- [Analysis charts](Analysis-Charts) — the consumers of `TransactionDao`'s aggregate streams


<details>
<summary>Sources (24 files at <code>a32e7f4</code>)</summary>

- [`docs/architecture/data-model.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/data-model.md)
- [`docs/architecture/testing.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/testing.md)
- [`drift_schemas/drift_schema_v1.json`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/drift_schemas/drift_schema_v1.json)
- [`drift_schemas/drift_schema_v3.json`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/drift_schemas/drift_schema_v3.json)
- [`drift_schemas/drift_schema_v4.json`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/drift_schemas/drift_schema_v4.json)
- [`drift_schemas/drift_schema_v5.json`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/drift_schemas/drift_schema_v5.json)
- [`drift_schemas/README.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/drift_schemas/README.md)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)
- [`lib/data/database/daos/account_type_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/account_type_dao.dart)
- [`lib/data/database/daos/category_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/category_dao.dart)
- [`lib/data/database/daos/exchange_rate_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/exchange_rate_dao.dart)
- [`lib/data/database/daos/pending_transaction_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/pending_transaction_dao.dart)
- [`lib/data/database/daos/shopping_list_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/shopping_list_dao.dart)
- [`lib/data/database/daos/transaction_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/transaction_dao.dart)
- [`lib/data/database/tables/accounts_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/accounts_table.dart)
- [`lib/data/database/tables/exchange_rates_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/exchange_rates_table.dart)
- [`lib/data/database/tables/pending_transactions_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/pending_transactions_table.dart)
- [`lib/data/database/tables/transactions_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/transactions_table.dart)
- [`lib/data/database/tables/user_preferences_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/user_preferences_table.dart)
- [`test/unit/repositories/_harness/generated/schema.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/_harness/generated/schema.dart)
- [`test/unit/repositories/_harness/test_app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/_harness/test_app_database.dart)
- [`test/unit/repositories/migration_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/migration_test.dart)
- [`test/unit/repositories/transaction_dao_slice_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/transaction_dao_slice_test.dart)

</details>

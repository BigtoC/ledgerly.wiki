# CSV import and export

Ledgerly moves history in and out of the app through two Settings screens: **Import from CSV** (`/settings/import`) reads a Fortune City (記帳城市) export *or* Ledgerly's own export, and **Export data** (`/settings/export`) writes a chosen date range to a CSV the user saves through the system save dialog. The two halves are designed as a pair: the export's columns are exactly the ones the importer reads, and a Ledgerly export re-imported into any install is recognised row by row.

Both directions are split the same way across the layers described in [Layer boundaries](Layer-Boundaries):

| Piece | Lives in | Responsibility |
|---|---|---|
| Pure parser | [`csv_import_parser.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/csv_import_parser.dart) | UTF-8 decode, quote check, `csv` decode, header and dialect detection, line numbering, per-row syntax and date parsing |
| Pure encoder | [`transactions_csv.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/transactions_csv.dart) | Rows → UTF-8 bytes with BOM, CRLF, formula escaping, `formatLocalIso8601` timestamps |
| File service | [`csv_file_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/csv_file_service.dart) | System picker and save dialog only; knows nothing about the CSV format; deletes the platform's cache copy |
| Use cases | [`csv_import_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/csv_import_use_case.dart), [`csv_export_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/csv_export_use_case.dart) | Isolate hop, currency lookup, rounding, dedupe, the atomic commit, and the file-service call |
| Repositories | [`transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart) | `insertImported` (keeps the caller's `createdAt`), `getImportSignatures` (narrow duplicate keys), `getDateBounds`, `getInDateRange` |
| Matcher | [`csv_import_matcher.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_import/view_models/csv_import_matcher.dart) | Pure matching of CSV Account and Category values against domain rows and `AppLocalizations` labels |
| Controller / state | [`csv_import_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_import/view_models/csv_import_controller.dart), [`csv_export_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_export/view_models/csv_export_controller.dart) | State machine, preview edits, `canCommit`, and the single FX refresh after a commit |

The commit and the export are **use cases**, not repositories or controllers, for reasons the source states directly: the commit coordinates four repositories inside one `db.transaction` — the role `RecurringGenerationUseCase` already plays — and both use cases own the `CsvFileService` call, so controllers never import `data/services/`. The providers `csvImportUseCaseProvider` and `csvExportUseCaseProvider` live in [`repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart) for the same reason, as `recurringGenerationUseCase` does.

## Two dialects behind one parser

`parseImportCsv` picks the format from the file itself: it counts how many of each dialect's **required** columns the header has, and takes the winner; a tie is Fortune City. Header names are matched after trimming, exactly and case-sensitively, order is irrelevant, and extra columns are ignored.

| | Fortune City | Ledgerly (own export) |
|---|---|---|
| Required header | `Account`, `Category`, `Amount`, `Currency`, `Recorded At` | `date`, `type`, `amount`, `currency`, `category`, `account`, `created_at` |
| Optional | `note` (missing → null memo) | `memo`, `id` (read only when it holds a UUID) |
| Never read | `Account ID` | `updated_at` |
| Timestamps | `Recorded At` as `yyyy/M/d H:mm[:ss]`, device-local wall time | `date` and `created_at` as local ISO 8601 with an offset |
| Row type | none — the day comes from Recorded At | `type` is `expense` or `income`; the `date` column's day wins |
| Identity | none | `id` → lower-cased `uuid` when it parses as a UUID (exports from schema v8 on) |

Because only Ledgerly rows carry a `type`, that field doubles as the dialect signal downstream: the amount rounding scale is `min(2, currency.decimals)` for Fortune City (whose exports carry float32 artifacts such as `23.6000003814697`) and the currency's full `decimals` for Ledgerly rows (exact amounts). Both go through `decimalStringToMinorUnits` in [`decimal_rounding.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/decimal_rounding.dart), never a `double`; see [Money and currency](Money-and-Currency).

## The load path

```mermaid
sequenceDiagram
  participant Screen as CsvImportScreen
  participant Ctl as CsvImportController
  participant UC as CsvImportUseCase
  participant Files as CsvFileService
  participant Worker as Worker isolate
  participant Repos as Repositories
  participant DB as AppDatabase
  Screen->>Ctl: pickFile
  Ctl->>UC: pickAndLoad
  UC->>Files: pick, then delete the platform cache copy
  UC->>Repos: currencyRepo.watchAll includeTokens true
  UC->>Worker: Isolate.run of parseImportCsv plus currency lookup and rounding
  Worker-->>UC: valid rows and row errors
  UC->>Repos: transactionRepo.getImportSignatures start and end
  UC-->>Ctl: CsvLoadResult with validRows, rowsToImport, errors
  Ctl->>Repos: category, account and account type watchAll includeArchived true
  Ctl->>Ctl: CsvImportMatcher.resolve, then state becomes preview
  Screen->>Ctl: commit
  Ctl->>UC: commit plan
  UC->>DB: db.transaction
  Note over UC,DB: recount duplicates, create types, accounts and categories, then insertImported in 1000-row chunks
  UC-->>Ctl: CsvImportResult
  Ctl->>Ctl: unawaited refreshAll when a non-default currency was imported
```

The whole import, from the picker to the result state.

### Parsing runs on a worker isolate

`pickAndLoad` reads the currency list first, then hands the bytes and the `Map<String, Currency>` to `_loadInBackground`, a **top-level** function that runs `_parseAndValidate` inside `Isolate.run`. Two constraints shape that code:

- Repository and `AppDatabase` handles **cannot be sent** across an isolate, so the closure must capture nothing but `bytes` and `currencies`. Keeping the entry point top-level is what makes that guarantee structural rather than accidental — no `this` in scope, no repository field in the closure.
- Parsing plus currency lookup plus rounding is pure once the currencies are known, which is why those three steps travel together and come back as one record of valid rows plus row errors. A `CsvFileException` crosses the boundary with its own type, so the controller still catches it by class.

The exporter does the mirror image: `CsvExportUseCase` reads transactions, categories and accounts on the UI isolate, then calls `encodeTransactionsCsv` inside `Isolate.run`, because encoding years of history can take longer than a frame.

### Row validation and error reporting

The parser rejects an unusable **file** with `CsvFileException(kind)` and skips an unusable **row** with a `CsvRowError`. The exception carries no file contents — only the kind and, for `missingColumns`, the missing header names — so it is safe to log by `runtimeType`.

| File-level `CsvFileErrorKind` | Trigger |
|---|---|
| `notUtf8` | `utf8.decode` throws |
| `empty` | No header, or no data rows after skipping blank lines |
| `missingColumns` | A required header is absent; the missing names travel on the exception |
| `parse` | An unpaired `"` — see below |
| `readFailed` | Any other load failure (picker, file system, repository reads) |
| `commitFailed` | Any exception inside the commit transaction; nothing was imported |

`csv` never throws on malformed input: an unterminated quoted field, or a stray character after a closing quote, silently swallows the remaining rows into one field. The parser therefore runs its own scan, `_quotedFieldsAreClosed`, before decoding and reports `parse` instead. Line endings are normalised to `\n` first, a leading BOM is stripped by the decoder once, and empty lines stay in the decoder output so the parser can compute physical line numbers itself: the header is line 1, and each subsequent row's number adds both the newline itself and the newlines inside its quoted fields.

| Row reason (`CsvRowErrorReason`) | Trigger |
|---|---|
| `columnCount` | Fewer fields than the highest required column index |
| `emptyAccount`, `emptyCategory` | Blank after trimming |
| `invalidType` | A Ledgerly `type` that is neither `expense` nor `income` |
| `invalidDate` | Unparseable date, or a value that names no real time such as `2026/02/30` |
| `invalidAmount`, `zeroAmount` | Not a plain decimal or outside 64-bit minor units; or rounding to 0 |
| `unknownCurrency` | The code is not in `currencies`; the code travels on the error |

A `CsvRowError` holds a 1-based line number and a reason, never field values, so the preview list and any log stay free of memos and amounts. The currency and amount checks live in the use case rather than the parser because they need the database; time validation uses a UTC wall-clock round-trip so a DST gap can never reject a real time, while the value itself is interpreted as device-local.

### Matching, and the account-resolution sheet

`CsvImportMatcher.resolve` is pure and receives the rows to import, the `Category` / `Account` / `AccountType` lists **including archived rows**, and one `AppLocalizations` per supported locale (`en`, `zh_TW`, `zh_CN` — bare `zh` is skipped because it resolves to English). Matching therefore never depends on the app's current locale. Normalisation is `normalizeImportKey` (trim + lowercase, Latin case only; CJK compares exactly, with no Traditional/Simplified conversion), shared from [`csv_import_keys.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/csv_import_keys.dart) so the preview's Salary count and the commit's routing cannot disagree. See [Internationalization](Internationalization).

The matcher lives in the UI layer because label matching needs `AppLocalizations` and the `*_display.dart` key helpers; the data layer stays locale-free.

Accounts resolve in tiers, first match wins:

| Tier | Condition | Initial resolution |
|---|---|---|
| `name` | Exactly one active account with that normalized name | that account |
| `ambiguousName` | Several active accounts with that name | none — the user must choose |
| `type` | The value is an account-type label and exactly one active account has that type | that account |
| `typeWithoutAccount` | Same, but no active account of that type | create an account of that type |
| `ambiguousType` | Same, but several active accounts have that type | none |
| `none` | Nothing matched | none |

`canCommit` is `importCount > 0` and every account entry having a non-null resolution, so only `ambiguousName`, `ambiguousType` and `none` block the Import button. Archived accounts and types never auto-match, but an archived account whose name normalises to the value is offered in `options` (labelled archived) so a user who retired an account after a first import does not create a duplicate. Creating an account picks its currency as the most frequent among its rows, a tie going to the default currency and then to the alphabetically first code.

Categories resolve by label index: `customName` plus the `l10nKey` label in every locale set; seeded candidates rank before custom ones, active before archived, then lowest `sortOrder`, then lowest `id`. When a value is carried by rows of both types, expense wins. Fortune City's income marker (收入 / the income label in any locale) is the one per-row resolution: each row goes to `category.income.salary` when its note is a Salary label in any locale (plus 薪资, the Simplified form of 薪資), otherwise to `category.income.other`. Ledgerly rows carry a type, so their categories are keyed by `(value, type)` and match only within it — one value such as English "Investment" can name both an expense and an income category.

`showCsvAccountResolutionSheet` renders the decision for a `CsvAccountMatch` through `showAdaptiveSheet` (bottom sheet below 600dp, dialog above): "create account of the matched type" when a type matched, "create type and account" always, and the existing-account list. It is a pure projection of the match and pops with the chosen `AccountResolution`, or null when dismissed; the controller's `setAccountResolution` / `setNewCategoryType` only rewrite the preview and recompute `canCommit` — the row counts and duplicate count never move, because the duplicate key ignores every preview choice.

## Duplicate detection: uuid first, then signature

`_withoutDuplicates` runs twice — once during the load, over every valid row, to decide what to match and preview, and again inside the commit transaction, which is authoritative. The precedence is fixed:

1. **A stored `transactions.uuid` wins.** A CSV row carrying a UUID is a duplicate when that UUID already exists in the database — whatever was edited since (amount, memo, category, date) — or when an earlier row in the same file already used it. The first occurrence in file order is kept.
2. **Everything else falls back to the signature** `(created_at to the unix second, amountMinorUnits, currency, memo ?? '')`. Matching is a multiset: per key, `max(0, countInFile − countInDb)` rows survive, so genuinely identical rows inside one file are kept and re-importing the same file inserts nothing.

A stored row matched by uuid is deliberately **left out of the signature counts**, otherwise the same stored row would absorb one signature-based row twice. Both the signature and the uuid match are bounded by the `created_at` range of the file's valid rows, which is sound because `createdAt` is never edited: the transaction form and `save` preserve it. The keys therefore depend only on CSV-derived values, which is what makes the duplicate count immune to account resolution, archiving, category renames and type toggles.

`TransactionRepository.getImportSignatures(start, endInclusive)` is the narrow read behind this: it returns only `uuid`, `createdAt`, `amountMinorUnits`, `currencyCode` and `memo` (never full `Transaction` domain objects), keyset-paged on `id` at 2,000 rows per page so no single query or isolate hop carries a whole export. The dedupe loops themselves yield to the event loop every 5,000 rows. Known limits, accepted by design: a device timezone change between two imports maps a Recorded At to a different unix second, and editing an imported row's amount or memo makes the original row importable again (unless the uuid catches it — for files exported from schema v8 on, it does).

## The commit is one Drift transaction

`CsvImportUseCase.commit` is called with a `CsvImportPlan` whose `rows` are `CsvLoadResult.validRows` — duplicates included — so the transaction can recount them. Everything below happens inside a single `db.transaction`:

1. **Recount duplicates** with `_withoutDuplicates(plan.rows)`; if the recount leaves a to-be-created type, account or category with no rows, it is never created.
2. **Create account types, accounts and categories** through their existing repositories' `save`, only for values some remaining row uses. Created rows are shared by every CSV value that normalises the same way — categories only when the chosen type matches too — so two values cannot create twins. This is also why the commit needs four repositories and one transaction.
3. **Resolve each row's category**, applying the income-by-note routing per row from the plan's `salaryNotes`.
4. **Sort rows by `(createdAt ASC, line DESC)`** and insert them in 1,000-row chunks (`_kInsertChunk`). Ids therefore ascend with time, and same-minute rows keep the order of a newest-first export — which is what keeps `watchRecentMemosForCategory` and within-day ordering sensible.
5. Each chunk calls `insertImported`, which pre-checks every distinct currency, keeps each row's own `createdAt` (the documented exception to "on insert both timestamps are set to now"), sets one `updatedAt` from the repository clock for the whole call, and leaves `amountFormula` null. Inside an outer transaction Drift runs each call as a savepoint, so the UI yields between chunks while any failure still rolls back every chunk plus every created type, account and category.

The returned `CsvImportResult` carries the commit-time counts, which can differ from the preview's. On the controller side, any exception maps to `CsvFileErrorKind.commitFailed` ("nothing was imported"), and a successful commit that inserted a currency other than the default triggers **one** `unawaited(exchangeRateRepository.refreshAll(defaultCurrency))` — never one per row. The screen blocks back navigation while committing (`PopScope`), so the transaction always completes or rolls back.

## The export side, and why the round trip is lossless

```mermaid
sequenceDiagram
  participant Screen as CsvExportScreen
  participant Ctl as CsvExportController
  participant UC as CsvExportUseCase
  participant Repos as Repositories
  participant Worker as Worker isolate
  participant Files as CsvFileService
  Screen->>Ctl: export with the picked day range
  Ctl->>UC: export with firstDay, lastDay and categoryName
  UC->>Repos: transactionRepo.getInDateRange start of firstDay to day after lastDay
  UC->>Repos: categoryRepo and accountRepo watchAll includeArchived true
  UC->>Worker: Isolate.run of encodeTransactionsCsv
  Worker-->>UC: UTF-8 bytes with BOM and CRLF line endings
  UC->>Files: save ledgerly_transactions_first_last.csv
  Files-->>UC: true, or false when the dialog was cancelled
  UC-->>Ctl: row count, 0 for an empty range, null on a cancelled save
```

The export, from the chosen day range to the system save dialog.

`CsvExportController` seeds the range from `getDateBounds()` (every transaction by default) and only ever exports on a button tap. `CsvExportUseCase.export` widens the two local days to `[startOfDay(firstDay), lastDay + 1 day)`, reads the rows, and returns `0` **without opening the dialog** when the range is empty. Names are read after the transactions with `includeArchived: true`, which always resolves because used accounts and categories are archived, never deleted.

`encodeTransactionsCsv` writes the header `id,date,type,amount,currency,category,account,memo,created_at,updated_at` as UTF-8 with a BOM (so Excel reads CJK names) and CRLF endings. The properties that make a Ledgerly export re-importable are all deliberate:

- **`id` carries the transaction's `uuid`**, not the integer primary key, because the integer id means nothing outside one install. This is the column the importer recognises on any device.
- **`amount` is a plain decimal at the currency's own `decimals`**, produced by `minorUnitsToDecimalString` from `decimal_rounding.dart` — the exact inverse of the importer's `decimalStringToMinorUnits`. Ledgerly rows are parsed at full `decimals`, so no value is rounded on the way back in. `amount_formula` is not exported at all.
- **`type` comes from the category**, so the importer can match categories within the right type.
- **Timestamps use `formatLocalIso8601`** (`YYYY-MM-DDTHH:mm:ss±HH:MM`, sub-second digits dropped), which is the format the parser expects for `date` and `created_at`. `date` is a local midnight and `created_at` is stored by Drift at unix-second precision, so both survive the trip exactly; `updated_at` is exported but never read, since the import assigns its own clock value.
- **Formula escaping is symmetric.** Category, account and memo text starting with `= + - @`, a tab or a carriage return gets a leading `'`, so a spreadsheet shows the text instead of running it. The parser strips exactly that prefix from Ledgerly text fields, so a memo such as `=1+1, "hi"` comes back verbatim.
- **Archived categories and accounts still resolve**, so an export spanning retirement of a category still imports.

[`test/integration/csv_round_trip_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/csv_round_trip_flow_test.dart) is the regression guard for the whole contract. Through the real exporter, the real import controller and real Drift, it exports a seeded database (one value in both category types, a custom income category, a formula-like account name and memo, a backdated JPY row), imports it into a fresh install resolving only the one undecided account, and asserts every transaction field matches by identity — uuid included. It then re-imports into **both** databases and expects 0 rows to import and 3 duplicates, and finally edits a row's amount and memo after the export and re-imports the original file: the stored uuid still recognises the row, nothing is imported, and the device copy wins. Run it with `flutter test test/integration/csv_round_trip_flow_test.dart`.

The file name offered to the save dialog is `ledgerly_transactions_<first-day>_<last-day>.csv`, built from the two chosen days.

## Privacy and operational limits

Rows in this flow carry memos and amounts, so **nothing anywhere in it logs a row**: not the parser, not the use cases, not the service. File names are never logged either (`CsvFileService`'s header says so). Failures surface as `CsvFileErrorKind`, and `CsvFileException` is built to be safe to log by `runtimeType` alone. This matches the wider rule in [Error handling](Error-Handling).

- The picker on Android and iOS copies the chosen file into the app cache or `tmp/`; `CsvFileService.pick` reads the bytes and then deletes that copy, comparing resolved symbolic links so `/var` and `/private/var` compare equal. Deletion failures are ignored — a leftover cache file must never fail an import.
- There is **no size or row cap**: the whole file is read into memory, parsed off the UI isolate, deduped in yielding chunks, and inserted in 1,000-row chunks inside one transaction, exactly so a large file is never rejected or truncated.
- Import is an explicit action only — no file watching, no share-intent handler — and nothing leaves the device.
- The export relies on `file_picker_darwin` (2.5.2+) to delete the temp copy its own save dialog creates, and the export screen warns on screen that the saved file is not encrypted; the import screen states that the file is read on this device only.

## Tests worth knowing about

| Suite | Guards |
|---|---|
| [`csv_import_parser_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/csv_import_parser_test.dart) | The 105-row Fortune City fixture, header/dialect detection, quoted memos with newlines and correct following line numbers, the unterminated-quote case, the Ledgerly format and its uuid column |
| [`transactions_csv_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/transactions_csv_test.dart) | BOM, CRLF, the uuid in `id`, the decimal amount per currency, quoting, formula escaping |
| [`csv_import_use_case_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/use_cases/csv_import_use_case_test.dart) | Multiset dedupe, uuid precedence over the signature, chunked inserts, atomicity when a chunk throws, income-by-note routing |
| [`csv_import_matcher_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/csv_import_matcher_test.dart) | Every match tier, locale independence, the income marker, archived rows |
| [`csv_import_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/csv_import_controller_test.dart) | `canCommit`, the single `refreshAll`, failure mapping |
| [`csv_file_service_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/services/csv_file_service_test.dart) | The cache-copy deletion and its path guards |
| [`csv_import_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/csv_import_flow_test.dart), [`csv_export_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/csv_export_flow_test.dart) | The two Settings screens end to end |
| [`csv_round_trip_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/csv_round_trip_flow_test.dart) | Export → import → re-import → edit-then-restore, the lossless contract |

See [Test strategy](Test-Strategy) for how these fit the wider suite.


<details>
<summary>Sources (17 files at <code>a32e7f4</code>)</summary>

- [`lib/app/providers/repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)
- [`lib/core/utils/csv_import_keys.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/csv_import_keys.dart)
- [`lib/core/utils/csv_import_parser.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/csv_import_parser.dart)
- [`lib/core/utils/decimal_rounding.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/decimal_rounding.dart)
- [`lib/core/utils/transactions_csv.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/transactions_csv.dart)
- [`lib/data/repositories/transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart)
- [`lib/data/services/csv_file_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/csv_file_service.dart)
- [`lib/domain/models/csv_import.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/models/csv_import.dart)
- [`lib/domain/use_cases/csv_export_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/csv_export_use_case.dart)
- [`lib/domain/use_cases/csv_import_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/csv_import_use_case.dart)
- [`lib/ui/features/settings/csv_import/view_models/csv_import_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_import/view_models/csv_import_controller.dart)
- [`lib/ui/features/settings/csv_import/view_models/csv_import_matcher.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_import/view_models/csv_import_matcher.dart)
- [`lib/ui/features/settings/csv_import/views/csv_account_resolution_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_import/views/csv_account_resolution_sheet.dart)
- [`test/integration/csv_export_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/csv_export_flow_test.dart)
- [`test/integration/csv_round_trip_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/csv_round_trip_flow_test.dart)
- [`test/unit/use_cases/csv_export_use_case_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/use_cases/csv_export_use_case_test.dart)
- [`test/unit/use_cases/csv_import_use_case_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/use_cases/csv_import_use_case_test.dart)

</details>

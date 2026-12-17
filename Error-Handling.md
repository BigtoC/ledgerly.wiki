# Typed errors, sealed outcomes and effect listeners

A failure in Ledgerly is typed at every boundary it crosses, and the *way* it is
reported is chosen by **when the user must see it**: while a stream is being read,
while a command the widget awaited is running, after that command has already
returned, or inside a long-running flow that renders its own progress. The four
channels are specified in `PRD.md` → *Error Handling Pattern* and summarized in
[the layer rules](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/layers.md).

```mermaid
flowchart TD
  A["A failure happens somewhere in data, domain or app"] --> B{"When must the user see it"}
  B -->|"while a read stream or query resolves"| C["Reads: AsyncValue becomes AsyncError, widget renders an error state"]
  B -->|"during a command the widget awaits"| D["Commands: controller returns a Freezed sealed outcome, widget switches on it"]
  B -->|"after the command returned, for example an undo window closing"| E["Effects: controller fires a sealed effect to its listener"]
  B -->|"a multi-step flow with its own progress UI"| F["State variants: the flow state itself has a failure variant"]
```

*Which of the four channels carries a given failure — the choice depends on when the widget can still react to it.*

## Why repositories throw instead of returning a `Result`

Services return records or throw; repositories map to domain models and either
re-throw or wrap. They never catch-and-return-null, and a generic `Result` wrapper
is explicitly rejected (`AGENTS.md`). The reason is mechanical: **Drift rolls back a
`db.transaction` only when an exception escapes it.** A `Result` returned from inside
a transaction body would let the transaction commit a half-applied write.

Multi-row writes are therefore wrapped in one transaction *and* rely on a throw for
their atomicity:

- `CategoryRepository.reorder(orderedIds)` writes every `sortOrder` inside
  `_db.transaction`, so a failure leaves the old order untouched — this replaced a
  controller loop of separate saves that could leave categories half-ordered.
- `TransactionRepository.insertImported` validates every currency code up front and
  then inserts the whole batch in one transaction.
- `CsvImportUseCase.commit` recounts duplicates, creates the accounts, account types
  and categories still needed, and inserts the rows in chunks **inside one
  transaction**, so any failure rolls the entire import back and the controller
  reports `CsvFileErrorKind.commitFailed` — nothing is imported.
- `RecurringGenerationUseCase` nests `db.transaction` per rule, which Drift translates
  to a `SAVEPOINT`: a failed rule rolls back only itself, and the failure-recording
  write is itself guarded so it cannot escape and roll back the outer bootstrap
  transaction.

The cost of this decision is that a failure can never be silently "handled" in the
data layer: the escape *is* the rollback. Controllers, not repositories, decide what
the user sees.

```mermaid
sequenceDiagram
  participant W as Widget
  participant C as Controller
  participant R as Repository
  participant DB as Drift transaction
  W->>C: await command
  C->>R: write call
  R->>DB: db.transaction body
  DB--xR: typed RepositoryException escapes
  Note over DB: the escape is what rolls the transaction back
  R--xC: typed exception
  C-->>W: sealed outcome variant
  W->>W: switch outcome and show message
```

*Why a thrown exception, not a returned value, is what keeps a multi-row write atomic.*

## Exception families and what each means for the UI

Every repository exception extends the shared abstract `RepositoryException` in
[repository_exceptions.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/repository_exceptions.dart).
All are `const`-constructible, `toString()` is `'$runtimeType: $message'`, and
`message` is intended for developer logs and test assertions — user-facing copy is
assembled by controllers from the subclass fields. That file holds only the
exceptions that cross repository boundaries; each repository keeps its own local
types (`AccountRepositoryException`, `CategoryRepositoryException`,
`TransactionRepositoryException`, `RecurringRulesRepositoryException`,
`ShoppingListRepositoryException`, `PendingTransactionRepositoryException`).

| Family | Raised when | What the UI does |
| --- | --- | --- |
| `CurrencyNotFoundException` | A write-path pre-check finds no `currencies` row for the code (`AccountRepository.save`, `AccountTypeRepository.save`/`upsertSeeded`, `TransactionRepository.save`/`insertImported`, `CurrencyRepository`, CSV import commit). Raised before Drift can surface an opaque `SqliteException`. | No dedicated variant: the controller logs the type and returns `.failed`, which the widget shows as the generic error snackbar. Reads use a non-null assert instead, unreachable under `foreign_keys = ON` plus the write-side check. |
| `CurrencyDecimalsMismatchException` | An upsert tries to change the `decimals` of an already-registered currency. | Refused, so it reaches the user as a failure rather than a silent widening of every stored amount in that currency. Logged by type only. |
| `AccountTypeNotFoundException` | `save` pre-checks an `account_types` id that does not exist. | Generic failure — a gap in the caller or the seed, not something the user can fix on the spot. |
| `AccountInUseException`, `AccountTypeInUseException` | A hard delete is blocked by a referencing `transactions` row. Callers should archive instead. | The delete affordance is only offered when the controller's derived `AccountRowAffordance` allows it; a blocked delete falls through to `.failed`. |
| `AccountHasRecurringRuleException`, `CategoryHasRecurringRuleException` | An archive is blocked because an active recurring rule still references the row. | Their own outcome variants: `ArchiveAccountOutcome.hasActiveRecurringRule()` and `ArchiveCategoryOutcome.hasActiveRecurringRule()`, each with its own localized message. |
| `AccountCurrencyLockedException`, `CategoryTypeLockedException`, `CategoryInUseException` | Account currency changed after transactions exist; category type changed after the first transaction; category hard-deleted while referenced or seeded. | Mapped where the user can act: `SaveAccountOutcome.currencyLocked()`, `DeleteCategoryOutcome.inUse()`; the rest fall to `.failed`. |
| `PreferenceDecodeException` | A `user_preferences` cell cannot be decoded into its typed shape. | A **read** error: it becomes the `SettingsState.error(error, stack)` variant of the preference stream. |
| `UpdateDownloadException`, `UpdateChecksumException`, `UpdateStorageException` | The update APK could not be downloaded, its SHA-256 does not match the release digest, or it could not be stored. | `AppUpdateController` maps `UpdateChecksumException` to `UpdateFailure.checksum` and `UpdateStorageException` to `.storage`; anything else, `UpdateDownloadException` included, becomes `UpdateFailure.network` in `AppUpdateState.failed(reason)`. |
| `BackupException(BackupFailure failure)` | Any Drive or auth failure the user can act on, mapped in one place, `BackupRepository._mapDio`: `noNetwork`, `storageFull`, `notAuthorized`; `newerSchema` and `corrupt` for an unusable restored file. | One exception carrying an enum instead of one subclass per failure; `BackupController._run` copies `e.failure` into `BackupState.failed(failure)`. Anything else becomes `unknown`. |
| `CsvFileException(CsvFileErrorKind kind, missingColumns)` | A whole CSV file is unusable: `notUtf8`, `empty`, `missingColumns`, `parse`, `readFailed`, `commitFailed`. | `CsvImportState.failure(kind, missingColumns: ...)`. The exception carries no file contents, so logging it by type is safe. |

Two patterns are worth noticing. First, exceptions that exist to *protect an
invariant* (currency decimals, account currency, category type) are thrown even
though the UI's common response is a generic failure. Second, failures the user can
act on carry structured data — an enum, a list of missing columns, a rule name — so the
controller can pick a message without parsing a string.

## The four channels in practice

### Reads: `AsyncValue`

A controller read through `StreamNotifier` / `AsyncNotifier` gets loading and error
from Riverpod, so it does not repeat them as state variants; the widget renders an
error state with retry. Streams that compose several upstreams inside a controller
(`SettingsController`, `AccountsController`, `PendingController`,
`ChartsController`) forward upstream failures into an `error(Object, StackTrace)`
variant of the slice state instead.

The Analysis charts slice adds one nuance: a *missing FX rate* is not an error at all.
`ExchangeRateRepository.fetchRate`/`refreshAll` deliberately swallow network failures
and log only the exception type, because a rate fetched opportunistically must never
disturb a save flow; a rate that fails a plausibility check is rejected without
logging either value. The gap then surfaces as data — `ChartsState.blockedByMissingRates`
with the prior chart kept visible — not as `ChartsState.error`. See
[Exchange rates](Exchange-Rates).

### Commands: a Freezed sealed outcome

Every controller command that can fail in a way the user must see returns a Freezed
sealed union declared in the slice's `*_state.dart` — for example
`SettingsWriteOutcome.ok | .failed` (one union shared by all seven preference
writes), `SaveTransactionOutcome.saved | .invalid | .failed`,
`DeleteTransactionOutcome.deleted | .notFound | .ignored | .failed`,
`DraftSubmissionOutcome.ok | .ignored | .failed`, and
`CategoryChipTapOutcome.openPicker | .manageCategories | .failed`.
(`PendingController.approve` is the one command that returns a plain `bool`, so its
button can reverse a success animation; its failure message still travels as an
effect.)

The controller, not the widget, owns the boundary:

- Put every `ref.read` **inside** the `try`, before the first `await` — reading a
  dependency on a disposed notifier throws.
- Map the typed exceptions the user must see with `on X` clauses to their own
  variants.
- Catch everything else: log `${e.runtimeType}` only and return `.failed`. The
  message never contains amounts, memos or payloads.
- A command that returns an outcome never throws.
- Declare a variant only when the widget does something different for it, and carry
  the caller's data (a saved row's id, a saved transaction) in the success variant.
- A post-commit step gets its own `try`. `RecurringRuleFormController.save` returns
  `SaveRecurringRuleOutcome.saved(savedId, generationFailed)` so a generation failure
  after the insert cannot become `.failed` and invite a duplicate insert;
  `resumeRule` returns `ok(null)` when the re-read fails.

Outcome unions live in `*_state.dart` partly because the layer rule
`widgets_forbid_data_internals` in
[import_analysis_options.yaml](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/import_analysis_options.yaml) forbids state files
from importing repositories (see [Layer boundaries](Layer-Boundaries)).
An outcome therefore *cannot* carry a repository exception type; the controller must
translate the failure into a domain-level variant, which is also why widgets never
need the repository's types.

Widgets `await` the command, check `mounted` (or `context.mounted`), then `switch`
exhaustively over the generated subclasses — never an `is` chain, so a new variant
fails to compile everywhere it is unhandled. A snackbar or inline message for
recoverable actions, a full-screen error for unrecoverable reads. No view catches a
command failure: the only `try` under `lib/ui/**/views/` is Home's day-step drain
(`try/finally` plus a `TickerCanceled` catch on its slide animation). Every catch of
a repository or controller failure lives in `view_models/*_controller.dart`,
`*_providers.dart`, repositories or use cases.
There are no unhandled Futures: a widget either awaits a command and handles its
outcome, or uses `unawaited(...)` on a command that cannot throw.

Widgets must also survive being gone when a command finishes — route pops, sheet
dismissals and root-messenger snackbars all outlive the widget that started the
command. An async command that writes `state` checks `ref.mounted` after every
`await`, guards its own `state = loading` and its `catch` write, and cancels timers
only while mounted.

### Effects: failures that arrive after the command returned

Some commands return an outcome and *still* fail later. The reference case is a
delete that commits when its undo window closes:

- `RecurringRulesController.deleteRule` returns `pending | notStarted`; a failed
  archive four seconds later is reported as `RecurringRulesDeleteFailedEffect`
  through `setEffectListener`.
- `PendingController.approve` returns a `bool` (so the button can reverse its
  success animation) and fires `PendingApproveSucceededEffect` /
  `PendingApproveFailedEffect`; the skip window's commit fires
  `PendingSkipFailedEffect` when its timer expires.
- `SliceDrilldownController` and `CategorySearchDetailController` use the same
  channel for a delete that commits after the list was left.

The host binds a listener that captures only the messenger and the message, and its
`dispose` unbinds only if it still holds the listener
(`removeEffectListener`), so a replacement binding is not cleared by a late dispose.
Where a screen's listener can outlive its widget, the late error is queued behind a
live Undo snackbar instead of clearing it; `PendingSnackBars` is mounted once above
the shell for exactly this reason, since a keep-alive controller outlives every
screen that lists pending rows.

### State variants: long-running flows

Flows that render their own progress carry the failure as a variant of their state:
`CsvImportState.failure(kind, missingColumns)`, `AppUpdateState.failed(reason)`,
`BackupState.failed(failure)`, and form hydration's `TransactionFormState.error`.
Command failures never enter a form's `error` variant: the form stays in `.data`,
clears its in-flight flag and returns a `failed` outcome that the screen maps to a
snackbar ([transaction entry](Transaction-Entry)).

## Logging rules

Logs are the one place where a handled failure can still leak financial data, so the
rule is narrow and absolute (`AGENTS.md` → *Security*):

- **Never log** transactions, amounts, totals, balances, currency sets, wallet data,
  memos or request payloads — nor a `DioException`'s message (it carries URLs and file
  ids) nor a file name or path.
- **Error logs carry `${e.runtimeType}` only.** Every catch-all in a controller uses
  that shape, and repository-level logs such as
  `ExchangeRateRepository: rate outside plausible range` deliberately omit the value.
- **`debugPrint` is not compiled out of release builds**, so it is not a debugging aid
  you may leave behind: there are no trace logs in shipped code, and a chart that once
  wrote grand totals to a release log had those prints deleted. A skipped CSV row is
  reported as `CsvRowError` with a line number, a reason enum and, for an unknown
  currency only, the offending code — never the row's memo, amount or account name —
  and the CSV import path has no `debugPrint` traces at all.
- `BackupRepository` logs nothing at all; the controller logs the type when the
  repository rethrows something it could not map.

## Failures above the controller

Not every failure reaches a widget through a controller. A backup restore that fails
while the app is starting is rolled back by `bootstrapFor` — the restored file is
deleted and the previous database restored — and the app shows "Restore failed. Your
previous data was kept." over splash or Home (see
[bootstrap and routing](Bootstrap-and-Routing)). Background work
whose caller does not await it does the same: `AvailableAppUpdate.checkAfter` catches
everything, logs `${e.runtimeType}` and returns, and
`BackupController.backUpIfDue` / `_isDue` swallow their failures so an unawaited
automatic backup cannot become an uncaught zone error.

## How this is tested

The pattern is verified at three levels (see [test strategy](Test-Strategy)):

- **One controller test per outcome variant.** Stub with mocktail `thenThrow` (for
  example `when(() => accountRepo.archive(2)).thenThrow(StateError('db closed'))`) and
  assert with Freezed value equality: `expect(outcome, const ArchiveAccountOutcome.failed())`.
- **Closing a screen mid-command.** Gate the repository call with a `Completer`, pop
  the route, complete the gate with an error, and assert nothing escapes
  (`expect(tester.takeException(), isNull)`). The controller-level version asserts the
  command still `completes`.
- **Effects and snacks that outlive their widget.** Show the Undo snackbar, pop the
  screen, tap Undo, and check both that no exception is thrown and which repository
  call happened — the failure case only reproduces when a snackbar is already on
  screen.
- **Layer rules.** `test/unit/architecture/layer_boundaries_test.dart` reads
  `import_analysis_options.yaml`, so a widget that reaches for a repository exception
  type, or a state file that imports a repository, fails CI before review.

## Related

- [Architecture overview](Architecture-Overview)
- [State and providers](State-and-Providers)
- [Layer boundaries](Layer-Boundaries)
- [Domain invariants](Domain-Invariants)
- [Exchange rates](Exchange-Rates)
- [Transaction entry](Transaction-Entry)
- [Test strategy](Test-Strategy)


<details>
<summary>Sources (34 files at <code>a32e7f4</code>)</summary>

- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md)
- [`docs/architecture/bootstrap.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/bootstrap.md)
- [`docs/architecture/layers.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/layers.md)
- [`docs/solutions/architecture-patterns/controller-command-outcomes-and-snackbar-actions-outliving-widgets.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/solutions/architecture-patterns/controller-command-outcomes-and-snackbar-actions-outliving-widgets.md)
- [`docs/solutions/performance-issues/flutter-performance-audit-riverpod-lifecycle-and-emit-path-fixes.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/solutions/performance-issues/flutter-performance-audit-riverpod-lifecycle-and-emit-path-fixes.md)
- [`import_analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/import_analysis_options.yaml)
- [`lib/app/providers/app_update_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/app_update_provider.dart)
- [`lib/data/repositories/account_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_repository.dart)
- [`lib/data/repositories/backup_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/backup_repository.dart)
- [`lib/data/repositories/category_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/category_repository.dart)
- [`lib/data/repositories/exchange_rate_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/exchange_rate_repository.dart)
- [`lib/data/repositories/repository_exceptions.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/repository_exceptions.dart)
- [`lib/data/repositories/transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart)
- [`lib/data/repositories/user_preferences_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/user_preferences_repository.dart)
- [`lib/domain/models/drive_backup.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/models/drive_backup.dart)
- [`lib/domain/use_cases/csv_import_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/csv_import_use_case.dart)
- [`lib/domain/use_cases/recurring_generation_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/recurring_generation_use_case.dart)
- [`lib/ui/features/accounts/view_models/accounts_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/view_models/accounts_controller.dart)
- [`lib/ui/features/analysis/charts/view_models/charts_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/charts_state.dart)
- [`lib/ui/features/analysis/charts/view_models/slice_drilldown_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/slice_drilldown_controller.dart)
- [`lib/ui/features/categories/view_models/categories_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/view_models/categories_controller.dart)
- [`lib/ui/features/home/view_models/pending_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/pending_controller.dart)
- [`lib/ui/features/home/views/pending_snack_bars.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/pending_snack_bars.dart)
- [`lib/ui/features/recurring/view_models/recurring_rule_form_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/view_models/recurring_rule_form_controller.dart)
- [`lib/ui/features/recurring/view_models/recurring_rules_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/view_models/recurring_rules_controller.dart)
- [`lib/ui/features/settings/backup/view_models/backup_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/backup/view_models/backup_controller.dart)
- [`lib/ui/features/settings/csv_import/view_models/csv_import_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_import/view_models/csv_import_controller.dart)
- [`lib/ui/features/settings/view_models/app_update_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/app_update_controller.dart)
- [`lib/ui/features/settings/view_models/settings_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/settings_controller.dart)
- [`lib/ui/features/settings/view_models/settings_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/settings_state.dart)
- [`lib/ui/features/transactions/view_models/transaction_form_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_state.dart)
- [`lib/ui/features/transactions/views/transaction_form_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/transaction_form_screen.dart)
- [`PRD.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/PRD.md)
- [`test/unit/controllers/accounts_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/accounts_controller_test.dart)

</details>

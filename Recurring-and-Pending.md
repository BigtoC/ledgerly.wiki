# Recurring rules and pending approval

Scheduled money movements in Ledgerly are a two-stage pipeline. A **recurring rule** never writes to `transactions` directly: when it comes due, the generation engine stages one or more **pending transaction** rows, and a human decision (approve or skip) is what finally turns a staged row into a real transaction. This page documents the rule shape and date math, the generation engine and its failure semantics, where the engine is invoked, and the approve/skip/undo behaviour shared by Home and `/settings/pending`.

## Rule shape and date stepping

A rule (`RecurringRule`) stores a fixed `amountMinorUnits`, `currency`, `categoryId`, `accountId`, optional `memo`, a raw `frequency` string (`daily` / `weekly` / `monthly` / `yearly`), the per-frequency anchor fields (`dayOfWeek` with 0=Sun..6=Sat, `dayOfMonth` 1–31, `monthOfYear` 1–12), pause flags (`isActive`, `isArchived`), and a **denormalised** `nextDueDate` so the engine can find due rules with a single indexed lookup ([recurring_rules_table.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/recurring_rules_table.dart)). The rule also carries `lastError` / `lastErrorAt`, the bookmark for the most recent generation failure.

The repository — not the engine — owns all date arithmetic and all reference validation ([recurring_rules_repository.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/recurring_rules_repository.dart)):

- **Insert validation.** Missing frequency fields raise `FrequencyFieldsMissingException`; an archived or missing category/account, or an unregistered currency code, raises `ArchivedReferenceException`.
- **Initial `next_due_date`** is computed from the frequency and "today": `daily` is today, `weekly` is the next matching weekday on or after today, `monthly`/`yearly` pick the next matching calendar date with the day clamped to the last day of shorter months and leap years.
- **Stepping** (`advanceDateByFrequency`) adds 1 day, 7 days, one month clamped to `dayOfMonth`, or one year clamped to `monthOfYear`/`dayOfMonth`.
- **Fast-forward** (`fastForwardToRecent`) walks the same stepping from `nextDueDate` until the next candidate would land after today, returning the most recent occurrence on or before today; exceeding `safetyCap` iterations throws `StateError` (the engine passes 10000).
- **Pause/resume.** Deactivating just flips `is_active`; resuming recomputes `next_due_date` from today, so missed periods are never back-generated.
- **Editing** affects future generations only. Existing pending rows are untouched, and `next_due_date` is recomputed from today only when the schedule itself changed (`frequency`, `dayOfWeek`, `dayOfMonth`, `monthOfYear`); an amount or memo edit preserves the stored date.
- **Archiving** is a soft delete (`is_archived = true`, `is_active = false`) and is idempotent.

## The generation engine

`RecurringGenerationUseCase` is constructed manually by its callers with a `RecurringRulesRepository`, a `PendingTransactionRepository`, and an `AppDatabase` handle; the DB handle exists solely so the engine can open Drift transactions ([recurring_generation_use_case.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/recurring_generation_use_case.dart)). It exposes two entrypoints:

| Entrypoint | Caller | Scope |
| --- | --- | --- |
| `execute({clock})` | bootstrap, at cold start | every active, non-archived rule with `next_due_date <= today`, via `findDue(today)` |
| `executeForRule(ruleId, {clock})` | `RecurringRuleFormController.save()` | exactly one rule, so today's pending row appears without waiting for the next cold start |

Both normalise the clock to midnight ("today"). `execute` returns early with an empty outcome list — opening no transaction — when nothing is due. `executeForRule` returns a `skipped` outcome (and writes nothing) when the rule is missing, paused, archived, or future-dated; in the future-dated case it still calls `clearFailure` so a stale error badge disappears once the user fixes the rule.

```mermaid
sequenceDiagram
    participant Caller as Bootstrap or form save
    participant UC as RecurringGenerationUseCase
    participant RR as RecurringRulesRepository
    participant DB as AppDatabase transaction
    participant PR as PendingTransactionRepository

    Caller->>UC: execute() or executeForRule(ruleId)
    UC->>RR: findDue(today)
    RR-->>UC: due rules
    UC->>DB: open outer transaction
    loop each due rule
        UC->>DB: nested transaction becomes a SAVEPOINT
        UC->>PR: existsForRuleAndDate(ruleId, currentDue)
        PR-->>UC: false
        UC->>PR: insert pending row for currentDue
        UC->>RR: advanceDateByFrequency(rule, currentDue)
        UC->>RR: advanceAfterGeneration(ruleId, nextDue)
        UC->>RR: clearFailure(ruleId)
        UC->>DB: release SAVEPOINT
        Note over UC,RR: on error the SAVEPOINT rolls back, then recordFailure runs inside a swallowed try
    end
    UC->>DB: commit outer transaction
    UC-->>Caller: RecurringGenerationResult with per-rule outcomes
```

Caption: one generation pass — outer transaction, per-rule nested transaction (Drift SAVEPOINT), pending insert, date advance, and failure recording.

### Catch-up cap and fast-forward

`_processRule` loops while the current due date is not after today **and** fewer than `catchUpCap` (= 12) occurrences have been processed. Each iteration is counted in `generated` whether or not a row was actually inserted, then the date steps by one frequency interval. If the loop exits because it hit the cap and dates are still remaining (`generated == catchUpCap && !currentDue.isAfter(today)`), the engine calls `fastForwardToRecent` to jump to the most recent occurrence on or before today, steps one interval past it, and marks the outcome `capped = true`. A daily rule that has been silent for 30 days therefore produces exactly 12 pending rows and lands `next_due_date` on the day after today; both the unit and the integration suite assert that exact shape ([recurring_generation_use_case_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/use_cases/recurring_generation_use_case_test.dart), [recurring_transaction_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/recurring_transaction_test.dart)).

### Idempotency

Two independent layers prevent duplicate staged rows for the same occurrence:

1. **Fast-path check** — `pendingRepo.existsForRuleAndDate(ruleId, currentDue)` queries for an existing row with `source = 'recurring'`, the same `recurring_rule_id`, and the same `date`. When it returns true the insert is skipped, but the date still advances and `generated` still increments.
2. **Database backstop** — the partial unique index `idx_pending_recurring_unique_partial` on `pending_transactions(recurring_rule_id, date) WHERE source = 'recurring' AND recurring_rule_id IS NOT NULL`, created imperatively in `onCreate` and in the v3→v4 upgrade because Drift cannot express the partial `WHERE` clause declaratively ([app_database.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)).

Because both guards are scoped to rows that still exist, de-duplication is not a permanent record of "this occurrence was handled": an edit that changes the schedule recomputes `next_due_date` from today, which can re-stage an occurrence whose earlier pending row was already approved or skipped.

### Per-rule failure isolation

The pass opens one outer `db.transaction`, and each rule's work runs inside a **nested** `db.transaction`, which Drift translates into a `SAVEPOINT`. This gives per-rule isolation while still amortising the outer fsync cost. When a rule's processing throws, only that savepoint rolls back: the engine records the failure via `recurringRepo.recordFailure(rule.id, cause.toString(), now)` and returns a `failed` outcome, leaving sibling rules' pending rows intact.

The failure-recording write itself is wrapped in its own `try`/`catch` that swallows any error. That is deliberate: if `recordFailure` threw (locked DB, disk full, FK regression) it would escape into the outer transaction and roll back *every* sibling rule's rows. A swallowed failure is observable only through the returned `failed` outcome (`lastError` stays null) and the retry on the next cold start.

### Outcome contract

Every rule yields a `RecurringGenerationOutcome` carrying `ruleId`, `generated`, `capped`, and the `failed` / `skipped` flags; `execute` aggregates these into a `RecurringGenerationResult`. Callers can therefore surface cap-hit or failure state without parsing logs, and tests assert on outcomes rather than side effects.

## Where the engine runs

- **Cold start, off the critical path.** `bootstrapFor` launches the app and passes an `onFirstFrame` callback to `App`; inside it an `unawaited` closure calls `runRecurringGenerationFn(db)` (defaulting to `_runRecurringGeneration`, which builds the repositories and the use case) and catches every error. Generation failures therefore neither crash nor block startup, and the first frame renders against the pre-generation state. Ordering is pinned by [bootstrap_order_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/bootstrap_order_test.dart) (`runApp` then `runRecurringGeneration`), and the end-to-end firing against a real database is covered by `bootstrapFor() runs recurring generation as a post-seed step` in [recurring_transaction_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/recurring_transaction_test.dart).
- **After a form save.** `RecurringRuleFormController.save()` reads the repository and the use case provider *before* its first await (so a form closed mid-save still generates), inserts or updates the rule, then awaits `useCase.executeForRule(savedId)`. The rule is already persisted at that point, so a generation error must not be reported as a save failure — the user would retry and create the rule twice. A `failed` outcome or a thrown error both become `SaveRecurringRuleOutcome.saved(savedId, generationFailed: true)`, which the form screen renders as a "saved, but generation failed" snackbar before popping ([recurring_rule_form_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/view_models/recurring_rule_form_controller.dart), [recurring_rule_form_screen.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/views/recurring_rule_form_screen.dart)).

UI controllers reach the engine through `recurringGenerationUseCaseProvider`, which lives in `repository_providers.dart` because controllers are forbidden from importing `data/database/*` or `data/services/*` ([repository_providers.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)).

## The pending staging table

`pending_transactions` is a universal staging table discriminated by `source` (`'blockchain'` or `'recurring'`); recurring rows fill `recurring_rule_id` and leave the blockchain columns null ([pending_transactions_table.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/pending_transactions_table.dart)). `PendingTransactionRepository` is the single source of truth over it and never lets Drift rows escape ([pending_transaction_repository.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/pending_transaction_repository.dart)).

- `watchAll()` streams rows ordered by `date DESC, id DESC`, filtered to `source = 'recurring'` in the DAO for v1 ([pending_transaction_dao.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/pending_transaction_dao.dart)). The repository then maps currencies, accounts, and categories in batch and **drops any row whose currency is unregistered or whose account/category is missing or archived** — the user's recovery path is to un-archive the reference in Settings, after which the row reappears on the next emission.
- `countByRecurringRule(ruleId)` backs the edit form's "this change will not affect the N pending items" notice.
- `approve` and `reject` own the only two ways a row leaves the table.

## Approve versus skip

```mermaid
flowchart TD
    Tile["Pending tile on Home or at /settings/pending"] --> Approve["Approve circle button"]
    Tile --> Skip["Swipe left then Skip"]
    Approve --> Preflight{"Row exists, has category, account and category active, currency registered?"}
    Preflight -- "no" --> ApproveError["PendingTransactionRepositoryException, row stays, error snackbar"]
    Preflight -- "yes" --> ApproveTx["One transaction: save Transaction then delete pending row"]
    ApproveTx --> Approved["Approved snackbar, Home pins to the row's day"]
    Skip --> Window["Row hidden in memory, skippingId set, 4 s undo timer starts"]
    Window --> Undo{"Undo tapped before the timer expires?"}
    Undo -- "yes" --> Restored["Timer cancelled, row returns, no repository write"]
    Undo -- "no" --> Reject["repository.reject deletes only the pending row"]
    Reject --> Untouched["Parent rule untouched, next_due_date already advanced"]
```

Caption: the two terminal actions on a pending row — atomic approve into `transactions`, or per-occurrence skip after the undo window.

**Approve** is atomic. `DriftPendingTransactionRepository.approve` first validates the row (exists, has a `categoryId` — `Transaction` requires one, account active, category active, currency registered) and throws `PendingTransactionRepositoryException` on any violation. It then runs `_txRepo.save(tx)` and `_dao.rejectRow(pendingId)` inside a single `_db.transaction`, so either both happen or neither does. The saved transaction inherits the **pending row's date**, never "today" — approving a yesterday-dated occurrence books it on yesterday ([pending_transaction_repository.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/pending_transaction_repository.dart)). Sibling pending rows of the same rule are never cascaded.

**Skip** is a single-occurrence rejection with an undo window. `PendingController.skip(id)` performs no database write: it stores `_skippingId`, which `PendingData.visibleOn` filters out of the rendered list, and starts a `kUndoWindow` (4 seconds) timer ([pending_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/pending_controller.dart), [pending_state.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/pending_state.dart)). `undoSkip()` cancels the timer and clears `skippingId` — the repository is never touched. When the timer fires, `reject(id)` deletes the pending row through `_dao.rejectRow`, which is idempotent for a missing id. Skipping never modifies the parent rule: `next_due_date` was already advanced when the row was generated, so the skipped occurrence does not come back. Starting a second skip while one is pending commits the first immediately, so only one row is ever inside the window. `approve` returns a bool rather than throwing, which lets the approve button reverse its 200 ms success animation when the call fails.

## The two pending surfaces

Both surfaces render the same `PendingTile` and drive the same `PendingController`, and both rely on `PendingSnackBars`, which is mounted once above the shell in the router so the undo snackbar outlives any screen listing pending rows.

- **Home** — `PendingSection` is a sliver inserted between the summary strip and the transaction list on both Home layouts ([home_screen.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/home_screen.dart), [pending_section.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/pending_section.dart)). It is **day-scoped**: it shows only rows whose date matches Home's `selectedDay`, auto-hides when there are no visible rows, caps the rendered list at 5 tiles behind a "Show N more" expander, and renders an inline error banner on a `PendingError` state. Approving a tile also calls `homeController.pinDay(item.date)` so the new transaction's day is focused.
- **Settings › Pending transactions** (`/settings/pending`) — `PendingTransactionsScreen` shows every pending row from every day, in the repository's order (newest date first), using `visibleOn(null)` to skip the date filter ([pending_transactions_screen.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/pending_transactions_screen.dart), [router.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart)).

In both places the approve success snackbar is labelled with the pending row's `memo`, which doubles as the rule's user-visible name.

## Where failures surface

- A generation failure is persisted on the rule as `last_error` / `last_error_at` and shown as an error icon with a tooltip on the recurring rules list tile ([recurring_rules_screen.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/views/recurring_rules_screen.dart)). It is cleared by the next successful pass, and also by `executeForRule` when the rule is future-dated.
- A failed approve or a failed skip commit fires `PendingApproveFailedEffect` / `PendingSkipFailedEffect`, rendered as the generic error snackbar. On a failed skip the row becomes visible again, because `skippingId` is cleared before `reject` is attempted.
- A failed pending stream becomes `PendingError`, rendered as a load-error banner on Home and as plain error text on the settings page.

## Focused tests

| Test | What it pins |
| --- | --- |
| [recurring_generation_use_case_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/use_cases/recurring_generation_use_case_test.dart) | happy path, idempotent skip, the 12-row catch-up cap plus `fastForwardToRecent`, sibling isolation when one rule throws (and `recordFailure` called once), `executeForRule` skipping paused rules and clearing stale failures on future-dated ones |
| [recurring_rules_repository_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/recurring_rules_repository_test.dart) | initial-date computation, per-frequency stepping and clamping, pause/resume recomputation, archive and reference validation |
| [recurring_transaction_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/recurring_transaction_test.dart) | full pipeline on a real in-memory DB: rule → engine → pending row → advanced `next_due_date`, 3-day catch-up approving the oldest leaves siblings intact and dated correctly, the partial unique index backstop, the 30-day cap, and bootstrap firing generation on first frame |
| [pending_controller_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/pending_controller_test.dart) | loading/empty/error states, skip hides immediately without a write, undo cancels, timer expiry rejects, a failed reject restores the row, a second skip commits the first |
| [pending_approval_flow_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/pending_approval_flow_test.dart) | approve on Home inserts the transaction and deletes the pending row, siblings survive, Home is day-scoped, and approve/skip/undo work on `/settings/pending` and afterwards on Home |

## Related pages

- [Bootstrap and routing](Bootstrap-and-Routing) — the first-frame hook that triggers cold-start generation.
- [Data model and schema](Data-Model-and-Schema) — `recurring_rules`, `pending_transactions`, and the partial unique index.
- [Domain invariants](Domain-Invariants) — archive-instead-of-delete and reference-integrity rules the engine and approve path depend on.
- [Transaction entry](Transaction-Entry) — how an approved pending row becomes an ordinary transaction record.


<details>
<summary>Sources (22 files at <code>a32e7f4</code>)</summary>

- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/router.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart)
- [`lib/core/constants.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/constants.dart)
- [`lib/data/database/app_database.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/app_database.dart)
- [`lib/data/database/daos/pending_transaction_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/pending_transaction_dao.dart)
- [`lib/data/database/daos/recurring_rule_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/recurring_rule_dao.dart)
- [`lib/data/repositories/pending_transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/pending_transaction_repository.dart)
- [`lib/data/repositories/recurring_rules_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/recurring_rules_repository.dart)
- [`lib/domain/use_cases/recurring_generation_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/recurring_generation_use_case.dart)
- [`lib/ui/features/home/view_models/pending_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/pending_controller.dart)
- [`lib/ui/features/home/view_models/pending_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/pending_state.dart)
- [`lib/ui/features/home/views/pending_section.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/pending_section.dart)
- [`lib/ui/features/home/views/pending_snack_bars.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/pending_snack_bars.dart)
- [`lib/ui/features/home/views/pending_transactions_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/pending_transactions_screen.dart)
- [`lib/ui/features/recurring/view_models/recurring_rule_form_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/view_models/recurring_rule_form_controller.dart)
- [`lib/ui/features/recurring/views/recurring_rule_form_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/views/recurring_rule_form_screen.dart)
- [`lib/ui/features/recurring/views/recurring_rules_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/views/recurring_rules_screen.dart)
- [`test/integration/pending_approval_flow_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/pending_approval_flow_test.dart)
- [`test/integration/recurring_transaction_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/recurring_transaction_test.dart)
- [`test/unit/app/bootstrap_order_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/bootstrap_order_test.dart)
- [`test/unit/controllers/pending_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/pending_controller_test.dart)
- [`test/unit/use_cases/recurring_generation_use_case_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/use_cases/recurring_generation_use_case_test.dart)

</details>

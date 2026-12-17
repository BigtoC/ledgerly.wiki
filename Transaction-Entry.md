# Recording, editing and deleting a transaction

A transaction is recorded through one screen, `TransactionFormScreen`, which the router opens as a full-screen modal route and which is driven by a single `TransactionFormController`. Home is where the flow begins and ends: it feeds the selected day into the form, and it pins the form's result back into view on the way out. This page follows that round trip — Home's stream composition, the form's four hydration modes, the keypad accumulator that produces the amount, the save/edit/delete commands and their failure semantics, memo suggestions, and the shopping-list-draft modes that share the same screen.

Money itself (minor units, `currencies.decimals`, formatting) is covered by [Money, currency decimals and conversion](Money-and-Currency); the row shape by [Data model and schema](Data-Model-and-Schema); the typed-exception and outcome conventions by [Error handling](Error-Handling).

## Entry points and modes

Four routes build a `TransactionFormMode` and hand it to the screen ([router.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart#L163-L236)):

| Route | Mode | Hydration source |
| --- | --- | --- |
| `/home/add` | `AddTransactionMode(initialDate?)` from the route extra `{'initialDate': DateTime}` | blank form |
| `/home/edit/:id` | `EditTransactionMode(transactionId)` | the existing `transactions` row |
| `/home/shopping-list/new` | `AddShoppingListDraftMode()` | blank form |
| `/home/shopping-list/:itemId` | `EditShoppingListDraftMode(shoppingListItemId)` | the `shopping_list_items` draft |

The mode is data, not a flag: the controller switches on it for hydration and command availability, and the screen switches on it for the AppBar title, the CTA set, and which category types the picker lists ([transaction_form_state.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_state.dart#L33-L63)). Anything unrecognised in the `/home/add` extra is ignored and yields a plain `AddTransactionMode()` ([router.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart#L385-L396)).

## Home's day-bounded stream composition

Home never reads "all transactions". `HomeController` composes four upstream streams into one `HomeState`, and every one of them is bounded by calendar day or month ([home_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_controller.dart#L1-L30)):

| Stream | Role |
| --- | --- |
| `watchByDay(selectedDay)` | the selected day's rows, reverse-chronological, window `[localMidnight, localMidnight + 24h)` |
| `watchDaysWithActivity()` | newest-first days that have any transaction — used only for first-run detection |
| `watchDailyTotalsByType(summaryDay)` | the day's expense/income split per currency for the summary strip |
| `watchMonthNetByCurrency(summaryDay)` | the month net per currency |

The composition is an internal `_Composer` stream controller rather than a `StreamProvider`, so `ref.onDispose` can cancel all four subscriptions deterministically. Three behaviours make the day view correct rather than merely fast:

- **Staleness guard.** `_subscribeDay` bumps a generation counter on every re-subscribe and additionally discards any emission that contains a row dated outside the target day, so a late emission from the previous day's query cannot paint the wrong rows ([home_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_controller.dart#L165-L185)).
- **All-or-nothing emit.** `_emitIfReady` waits until all four latest values exist; while any is missing nothing is emitted. Once ready it emits `HomeState.empty` when the activity list is empty (no transaction history at all) and `HomeState.data` otherwise — so a gap day with history still renders as data with an empty list ([home_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_controller.dart#L231-L268)).
- **Summary-day re-anchoring.** The two summary subscriptions key on a "summary day" that starts at today, follows every selected-day change, and is re-anchored to the new today by `_syncTodayAnchor` when the wall clock has crossed midnight. No midnight timer is scheduled; rollover is corrected on the next interaction.

Day navigation is true calendar stepping (`±1 day`), floored at 1900 and capped at today; the chevrons derive from the date comparison, not from activity days.

### Pinning the saved day

`pinDay(day)` normalises to local midnight, stores `_selectedDay`, and calls `changeSelectedDay`, which re-subscribes both the day stream and the two summary streams ([home_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_controller.dart#L60-L69)). `HomeScreen` is what makes the round trip land in view: `_onAddPressed` pushes `/home/add` carrying the currently selected day as `initialDate`, `_onEditRow` pushes `/home/edit/:id`, and both `await` the popped `Transaction` and call `pinDay(saved.date)` ([home_screen.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/home_screen.dart#L245-L270)). A row saved with a date different from the one Home was showing (or from the gap day the FAB started on) therefore becomes visible immediately, without any manual navigation.

## Form state and hydration

`TransactionFormState` is a sealed Freezed union with four variants: `loading` before hydration resolves, `empty` with a `TransactionFormEmptyReason` (`noActiveAccount`, `notFound`, `draftNotFound`), `data` (the live form), and `error` for an irrecoverable hydration failure. `canSave`, `canSaveDraft`, and `canConvertDraft` are getters on the union that return `false` on every variant except `data`, so widgets read them uniformly ([transaction_form_state.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_state.dart#L284-L332)).

`hydrate(mode)` dispatches to the matching entry point; `retryHydration()` re-runs the last mode after a dependency-recovery detour such as "create account" ([transaction_form_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart#L87-L100)). Each path sets `loading` first, then resolves its dependencies in order:

- **Add (`hydrateForAdd` / `_hydrateBlank`).** Resolves the default account as `user_preferences.default_account_id` (if present and not archived) → last-used active account → first active account. None means `empty(noActiveAccount)`. `date` is `startOfDay(initialDate ?? now)`, `displayCurrency` is the account's currency with `currencyTouched: false`, and the keypad resets to `KeypadState.initial()`.
- **Edit (`hydrateForEdit`).** Reads the transaction, then its account, then its category. A missing transaction *or* a missing account yields `empty(notFound)`. The keypad is rebuilt from the stored amount and formula, `displayCurrency` is the stored transaction currency with `currencyTouched: true`, and `editingId` plus `originalCreatedAt` are recorded so the save can update in place.
- **Edit draft (`hydrateForShoppingListDraft`).** Reads the draft, then account and category; a missing draft yields `empty(draftNotFound)`, a missing account `empty(noActiveAccount)`. When the draft carries `draftCurrencyCode` and it resolves, that currency becomes `displayCurrency` with `currencyTouched: true`; otherwise the account currency is used with `currencyTouched: false`. The keypad is rebuilt only for a positive draft amount.

```mermaid
flowchart TD
    Mode["hydrate(mode)"] --> Add["Add / AddShoppingListDraft: blank form"]
    Mode --> Edit["Edit: load transaction, account, category"]
    Mode --> Draft["EditShoppingListDraft: load draft, account, category, currency"]
    Add --> Data["data"]
    Edit --> Data
    Draft --> Data
    Add --> EmptyA["empty noActiveAccount"]
    Edit --> EmptyE["empty notFound"]
    Draft --> EmptyD["empty draftNotFound"]
    Add -.-> Error["error on a failed read"]
    Edit -.-> Error
    Draft -.-> Error
```

Caption: the three hydration shapes and the four states they can land in.

### Hydration failures are state, never exceptions

Every hydration body is wrapped in a `try`/`catch`; a failed read assigns `TransactionFormState.error(e, st)` and the future completes normally. Nothing in the hydration path throws at the caller, which is why the screen can `unawaited(...)` the call from `initState` ([transaction_form_screen.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/transaction_form_screen.dart#L68-L79)).

The same `try` blocks check `if (!ref.mounted) return;` after each `await`. That is the post-dispose no-op rule: the provider is auto-dispose, so when the form closes mid-read, hydration stops at its next `await`, skips the remaining reads, and never writes `state`. Calling a hydration entry point *after* the form has closed also completes normally rather than faulting ([transaction_form_controller_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/transaction_form_controller_test.dart#L365-L430)).

## The amount: keypad and formula

The amount is accumulated in integer minor units by `KeypadState`, a pure value type with no Flutter, Riverpod, or Drift imports. Every method takes the active currency's `decimals`, so one class drives a 2-decimal USD keypad, a 0-decimal JPY keypad, and an 18-decimal ETH keypad; digits clamp once `fractionalDigitsEntered == decimals`, and `pushDecimal` is a no-op when `decimals == 0` ([keypad_state.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/keypad_state.dart#L1-L50), [pushDecimal](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/keypad_state.dart#L305-L330)).

The keypad is a small left-to-right calculator with four operators plus `%`. Its state carries `formulaOperands`/`formulaOperators` as the only record of the expression, so the running total, the pending operator, and the last operand are all derived rather than duplicated. Notable rules:

- **Left-to-right folding.** `1 + 2 × 2` is 6, not 8; a subtotal may go negative (`5 − 10 + 20` = 15) while the finished result is clamped to zero, because amounts are never negative. Division by zero yields 0 rather than an error ([keypad_state.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/keypad_state.dart#L620-L701)).
- **Percent.** After `+`/`−` a percent is a fraction of the running total (`200 − 10 %` = 180); after `×`/`÷` it is a plain fraction (`200 × 10 %` = 20); with no operator it shows immediately (`10 %` = 0.1) and is still a formula.
- **Expression-aware backspace.** Backspace walks back through the expression: a result reopens its last operand, a dangling operator is removed and the previous operand reopened, `%` is stripped but the number kept.

The controller keeps the engine private and mirrors a snapshot into `state.data.keypad` after every command, so widgets never read notifier fields. `_copyWithKeypad` always writes `state.amountMinorUnits` as the value `=` *would* produce, not the operand being typed — mid-expression the form already holds 3 for `1 + 2`, so validation and every submit path see the finished result ([transaction_form_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart#L350-L374)).

### Storing and reloading the expression

`amount_formula.dart` is the codec for `transactions.amount_formula` ([amount_formula.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/amount_formula.dart#L1-L30)):

- The stored form is **canonical ASCII** — `.` as the decimal separator, no trailing fractional zeros, `+ - * /`, a trailing `%` on a percent operand, no spaces — so it does not depend on the locale that wrote it.
- Wherever `×` or `÷` follows `+` or `−` the expression so far is bracketed (`(1+2)*2`), so a reader applying normal precedence also gets the left-to-right answer. The same rendering drives the on-screen history line.
- A plain amount stores a **null** formula; a formula always has an operator or a percent.
- `parseAmountFormula` returns null for anything malformed, for a plain amount, for more fractional digits than the currency allows, on int overflow, and — via a re-encode comparison — for any bracketing or operator mixing that does not match what `encodeAmountFormula` writes (so `1+2*2` and `1+(2*2)` are both rejected).

Hydration replays a stored formula so the user can keep editing the expression, but **the stored amount stays authoritative**: `_keypadForStored` falls back to `KeypadState.fromAmount` when the formula does not parse or does not recalculate to the stored amount ([transaction_form_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart#L790-L818)). The write side is symmetric: the repository always writes `amount_formula`, so an edit that drops the expression clears it.

## Field commands and the currency invariants

Every command returns early unless the state is `TransactionFormData` and neither `isSaving` nor `isDeleting` is set; `selectCategory` and `selectMemoSuggestion` additionally require `submissionAction == none`. This is the serialization half of the double-tap guard.

The form's currency is **user-owned and independent of the account's currency** ([money-and-currency.md](Money-and-Currency) covers the read side):

- On hydration `displayCurrency` is seeded from the account with `currencyTouched: false`. While it is false, `selectAccount` re-seeds `displayCurrency` from the new account's currency; once the user picks a currency in the picker, `selectCurrency` sets `currencyTouched: true` and later account changes only update `selectedAccount` ([transaction_form_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart#L380-L470)).
- Changing the currency or the account while the amount or the keypad has visible input is destructive. Both commands **refuse** (no state change) unless the caller passes `clearAmountOnCurrencyChange` / `clearAmountOnChange`, so the widget's confirmation dialog stays the only gate; once confirmed, the keypad is cleared and the new currency applied. `selectCurrency` sets `currencyTouched: true` even on the clearing path.
- `setDate` normalises to local midnight and no-ops on the same moment; `setMemo` no-ops on an identical string. Both mark `isDirty`, which is what `PopScope` reads (`_canPop`) to demand a discard confirmation ([transaction_form_screen.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/transaction_form_screen.dart#L418-L436)).

### Memo suggestions

When a category is selected the screen renders `MemoSuggestions` under the memo field. `txMemoSuggestionsProvider(categoryId)` maps `watchRecentMemosForCategory(categoryId, limit: memoSuggestionLimit + 1)` — distinct trimmed memos ordered by most recent `updatedAt`, each carrying the account id of its most recently saved row — against the active-account list, so an archived account resolves to `null` ([transactions_providers.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transactions_providers.dart#L44-L90)). The widget shows the first `memoSuggestionLimit` (10) chips plus a "More" chip that opens a sheet backed by `txAllMemosProvider`.

Tapping a chip calls `selectMemoSuggestion`: it fills the memo and, when the suggestion's account differs and is non-null, calls `selectAccount(..., clearAmountOnCurrencyChange: true)` so memo and account move together and a currency change clears the amount without a dialog. An archived account (`account == null`) fills only the memo. The whole command is ignored while a draft submission is in flight.

## The save path, end to end

```mermaid
sequenceDiagram
    participant Screen as TransactionFormScreen
    participant Ctrl as TransactionFormController
    participant Repo as TransactionRepository
    participant Home as HomeScreen and HomeController

    Screen->>Ctrl: save()
    Ctrl->>Ctrl: finish pending expression, set isSaving
    Ctrl->>Repo: save(transaction built with displayCurrency)
    Repo->>Repo: pre-check currency FK
    Repo-->>Ctrl: re-read row or typed exception
    Ctrl-->>Screen: saved or failed outcome
    Ctrl->>Ctrl: unawaited FX fetch when currency is not the default
    Screen->>Home: pop with the saved transaction
    Home->>Home: pinDay(saved.date)
```

Caption: one save from the keypad back to a pinned Home day.

`save()` is the concrete path ([transaction_form_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart#L509-L570)):

1. If the state is not `data` or `!canSave`, return `SaveTransactionOutcome.invalid()` — nothing is written, and the screen flips on its inline amount/category hints. `canSave` requires `amountMinorUnits > 0`, a selected category, no `isSaving`/`isDeleting`, and `submissionAction == none`.
2. Finish any pending expression (press `=`), set `isSaving: true`.
3. Build the `Transaction`: `id` is `editingId ?? 0`, `currency` is **`displayCurrency`** (not the account's), `memo` collapses `''` to `null`, `amountFormula` is `_keypad.formula(decimals: displayCurrency.decimals)`, and `createdAt` is `originalCreatedAt ?? date` — a placeholder on insert.
4. Read `initialDefaultCurrencyProvider` and `defaultCurrencyProvider`; when the transaction's currency differs from the current default, capture a `fetchRate` closure (the exchange-rate repository) *before* the await. Any dependency failure here happens before the write.
5. `await repo.save(tx)`.
6. On throw: clear `isSaving` (only if `ref.mounted`) and return `failed()`. The state stays `.data` — `.error` is reserved for hydration, and the screen shows the save-failed snackbar with the form still open.
7. On success: `unawaited(fetchRate())` so the on-demand FX fetch starts immediately without blocking the pop, clear `isSaving`, and return `SaveTransactionOutcome.saved(saved)`.

Only the write can produce `failed`, so a row that was saved is never reported as failed. The FX fetch is deliberately not awaited and still completes when the auto-dispose controller is gone ([transaction_form_controller_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/transaction_form_controller_test.dart#L682-L750)). The screen's `_save` then pops the route with the `Transaction`, and Home's `_onAddPressed` / `_onEditRow` pins `saved.date` as described above.

### What the repository does with it

`TransactionRepository.save` is the single write path for `transactions` ([transaction_repository.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart#L498-L535)):

- **Currency FK pre-check.** It looks the currency code up in `currencies` first and throws a typed `CurrencyNotFoundException` when it is absent, rather than letting Drift surface an opaque `SqliteException`. Any seeded currency is accepted regardless of the account's currency, so a USD account may hold a JPY transaction — the mismatch exception is gone.
- **Insert** (`id == 0`) sets `createdAt = updatedAt = clock()` and returns the row re-read with its populated id. The controller's placeholder timestamps are overwritten.
- **Update** (`id != 0`) re-reads the stored row (throwing `TransactionRepositoryException` when it has vanished), writes `createdAt: stored.createdAt` and `updatedAt: clock()`, and returns the refreshed row. Because the DAO's `updateRow` is a full `replace` by primary key ([transaction_dao.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/transaction_dao.dart#L240-L246)), passing the stored `createdAt` explicitly is what preserves it — a mangled incoming value cannot corrupt the stored one.

## Deleting: confirm-then-commit in the form, undo window on list surfaces

Edit mode's AppBar delete button opens a confirmation dialog and, on confirm, calls `deleteExisting()` ([transaction_form_screen.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/transaction_form_screen.dart#L437-L486)). The command ([transaction_form_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart#L573-L602)) returns `ignored` in Add mode or while a save/delete is in flight, sets `isDeleting`, and maps `repo.delete(id)` to `deleted` (`true`) or `notFound` (`false`); a thrown failure clears `isDeleting` and returns `failed`. The screen pops on `deleted`, shows the not-found message and *then* pops on `notFound` (the row was removed on another screen), and shows the delete-failed snackbar and stays open on `failed`. While either flag is set, the form body is wrapped in `IgnorePointer` and `PopScope` refuses back navigation, so a delete cannot be raced by edits or a pop.

**The form's delete has no undo window.** The 4-second undo used elsewhere in the app is a list-surface pattern built on `kUndoWindow = Duration(seconds: 4)` ([constants.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/constants.dart#L1-L10)): hide the row immediately, keep a `pendingDeleteId` in memory, start a `Timer(kUndoWindow, ...)`, and commit the repository delete when it fires. `undoDelete()` cancels the timer and the repository is never touched; a second delete while one is pending commits the prior row immediately and starts a fresh window. For transactions this lives in `SliceDrilldownController.delete` ([slice_drilldown_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/slice_drilldown_controller.dart#L1-L15)) and `CategorySearchDetailController.deleteTransaction` ([category_search_detail_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/search/view_models/category_search_detail_controller.dart#L136-L180)); the pending-row skip and shopping-list item delete use the identical shape. The UI half is `showUndoSnackBar`, which clears older snackbars first and sets `duration: kUndoWindow` with `persist: false` so the snackbar cannot outlive the change it belongs to ([undo_snack_bar.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/widgets/undo_snack_bar.dart#L1-L26)).

**Post-dispose no-op.** The controllers that own an undo timer cancel it and drop the pending id in `ref.onDispose`, so a disposed list cannot fire a late delete. The form controller guards its own writes with `ref.mounted` on the save, delete, and draft paths — a command that resolves after the form closed reports its outcome to the caller without touching `state` ([transaction_form_controller_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/transaction_form_controller_test.dart#L752-L808)).

## Shopping-list draft modes and conversion

The same screen carries the shopping-list flows, where every save action writes a draft instead of a transaction ([transaction_form_controller.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart#L606-L760)):

- **`saveDraft()`** — in `AddTransactionMode` and `AddShoppingListDraftMode` it calls `ShoppingListRepository.insert` and returns `ok(ShoppingListEditResultAddedToList)`; in `EditShoppingListDraftMode` it calls `update` and returns `ok(ShoppingListEditResultSavedDraft)`. The draft amount and currency code are **both null when the amount is zero**, matching the repository's all-or-nothing pair invariant, and non-positive amounts are normalised to that empty pair ([shopping_list_repository.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/shopping_list_repository.dart#L300-L322)).
- **`convertDraft()`** — `EditShoppingListDraftMode` only. It passes the form snapshot to `ShoppingListRepository.convertToTransaction`, including `displayCurrency.code` and `_keypad.formula(...)`, and returns `ok(ShoppingListEditResultSavedTransaction)`.

Both commands are serialized by `submissionAction` (`none` / `saveDraft` / `convertDraft`) rather than `isSaving`, ignore repeats while in flight, and reset it to `none` on both success and failure. Their guard getters differ from `canSave` in ways the modes depend on:

| Getter | Requirement |
| --- | --- |
| `canSaveDraft` | an **expense** category is selected and no submission is in flight; amount may be zero and archived references do **not** block |
| `canConvertDraft` | `canSaveDraft` plus `amountMinorUnits > 0`, the account not archived, and the category not archived |

`convertToTransaction` is fully atomic inside `_db.transaction`: it rejects a non-positive amount, confirms the draft still exists, verifies the account and the expense category exist and are unarchived, resolves the currency, calls `TransactionRepository.save` (so transaction-write invariants stay in one place), and finally deletes the draft — a zero-row delete aborts the whole transaction. `ShoppingListRepository` depends on `TransactionRepository` purely for this one call ([shopping_list_repository.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/shopping_list_repository.dart#L220-L275)).

Screen behaviour differs per mode. `AddTransactionMode` shows an inline "Add to shopping list" action and pops with `null` after a successful draft save (no transaction result). `AddShoppingListDraftMode` has every Save write a draft, pops with `ShoppingListEditResultAddedToList`, and restricts the category picker to expense categories. `EditShoppingListDraftMode` has no AppBar save/delete, renders an inline "Save to transaction" plus "Save draft" row with archived-reference warnings, and auto-pops with `ShoppingListEditResultMissingDraft` (via a post-frame callback) when hydration reports `draftNotFound`.

## Verification

- [transaction_mutation_flow_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/transaction_mutation_flow_test.dart) drives the real shell: FAB → Add → Save persists a row and returns to Home, a currency change to JPY saves a cross-currency row, a gap-day add pins the new row to that day, and an edit round trip preserves `createdAt`.
- [transaction_form_controller_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/transaction_form_controller_test.dart) covers post-close hydration (`TC05`, `TC12`, `TC13`, `TC05c`), expression finishing on save (`TC60b`, `TC60c`), save failure and post-dispose save (`TC61`, `TC61b`, `TC61c`), delete outcomes (`TC63`–`TC65`), command serialization (`TC66`, `TC67`), the `currencyTouched` matrix (`TC81`–`TC87`), destructive-clear refusal (`TC38`, `TC39`), and memo suggestions (`TC100`–`TC105`).
- [transaction_form_formula_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/transaction_form_formula_test.dart) covers storing, replaying, extending, and dropping formulas (`TF01`–`TF18`); [keypad_decimal_math_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/keypad_decimal_math_test.dart), [keypad_formula_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/keypad_formula_test.dart) and [amount_formula_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/amount_formula_test.dart) cover the pure keypad and codec.
- [transaction_repository_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/transaction_repository_test.dart) pins the write contract: unknown currency throws with no row inserted (`T-currency-fk-01`), cross-currency saves succeed (`T-currency-fk-02`), insert/update timestamps (`T-timestamps-01`–`03`), delete booleans (`T-delete-01`/`02`), and day-boundary streams (`T-day-01`–`04`).
- [transaction_form_shopping_list_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/transaction_form_shopping_list_test.dart) covers the draft modes including `TFSL12` (conversion stores the typed formula); [shopping_list_path_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/integration/shopping_list_path_test.dart) covers capture → draft → conversion end to end; [transaction_form_screen_test.dart](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/transactions/transaction_form_screen_test.dart) covers the screen-level guards (blocked back-nav during save/delete, discard dialog, failure snackbars, memo chips).


<details>
<summary>Sources (19 files at <code>a32e7f4</code>)</summary>

- [`lib/core/constants.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/constants.dart)
- [`lib/data/repositories/shopping_list_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/shopping_list_repository.dart)
- [`lib/data/repositories/transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart)
- [`lib/ui/core/widgets/undo_snack_bar.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/widgets/undo_snack_bar.dart)
- [`lib/ui/features/analysis/charts/view_models/slice_drilldown_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/view_models/slice_drilldown_controller.dart)
- [`lib/ui/features/analysis/search/view_models/category_search_detail_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/search/view_models/category_search_detail_controller.dart)
- [`lib/ui/features/home/view_models/home_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/home_controller.dart)
- [`lib/ui/features/home/view_models/pending_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/view_models/pending_controller.dart)
- [`lib/ui/features/home/views/home_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/home_screen.dart)
- [`lib/ui/features/shopping_list/view_models/shopping_list_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/shopping_list/view_models/shopping_list_controller.dart)
- [`lib/ui/features/transactions/view_models/amount_formula.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/amount_formula.dart)
- [`lib/ui/features/transactions/view_models/transaction_form_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart)
- [`lib/ui/features/transactions/view_models/transaction_form_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_state.dart)
- [`lib/ui/features/transactions/view_models/transactions_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transactions_providers.dart)
- [`lib/ui/features/transactions/views/memo_suggestions.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/memo_suggestions.dart)
- [`lib/ui/features/transactions/views/transaction_form_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/transaction_form_screen.dart)
- [`test/unit/controllers/transaction_form_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/transaction_form_controller_test.dart)
- [`test/unit/controllers/transaction_form_formula_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/transaction_form_formula_test.dart)
- [`test/unit/repositories/transaction_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/transaction_repository_test.dart)

</details>

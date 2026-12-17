# Managing accounts, account types and categories

Accounts, account types and categories are the reference data that transactions and recurring rules point at, and they are the rows a user renames, recolours, reorders and retires. Three repositories own every write: [`AccountRepository`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_repository.dart), [`AccountTypeRepository`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_type_repository.dart) and [`CategoryRepository`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/category_repository.dart). Controllers derive what the UI may offer and translate failures into sealed outcomes; widgets switch on those outcomes and never import a repository exception.

| Layer | Owns | Examples |
|---|---|---|
| Repository | Every invariant that must survive any caller | seeded identity by `l10n_key`, the category type lock, archive-versus-delete guards, foreign-key pre-checks before SQLite can raise an opaque error |
| Controller | What a row is *offered*, and the guards that depend on user preference | which affordance a row shows, blocking archive/delete of the current default account, mapping exceptions to outcomes |
| Widget | Courtesy and copy | disabling the type segmented control in Edit mode, snackbars, keeping a form open for retry |

The split matters because a disabled control is a courtesy, not an enforcement — see [Domain invariants](Domain-Invariants) for the full list and what breaks when one is violated.

## Creating and editing an account

Settings opens the manage-accounts surface, whose `Create account` CTA pushes `/settings/manage-accounts/new` (and a row tap pushes `/settings/manage-accounts/:id`); both render `AccountFormScreen` full-screen at every width. The form hydrates from `accountFormSeedDataProvider(accountId)`: Add mode seeds the currency from `user_preferences.default_currency`, Edit mode loads the account plus its `AccountType`. A missing row renders a not-found surface whose post-frame callback pops (or `go('/settings')` on a cold-start deep link).

Fields are name, account type, currency, opening balance, colour and icon. Save stays disabled until the name is non-blank, a type and a currency are picked, and the opening balance parses through `AmountMinorUnitsField` (integer minor units). Choosing an account type fills the icon from the type when no icon has been selected yet, and fills the currency only when none is set: in Add mode the form has already seeded the currency from `user_preferences.default_currency`, so an account type's `default_currency` is a fallback rather than the primary source. That split is deliberate — `AccountRepository` validates only the code it is handed and documents the default-currency chain as the caller's job, so the policy lives in the form. The currency picker offers only rows from `selectableCurrenciesProvider`, whose `watchAll` excludes token currencies.

`AccountFormActions.save(draft)` never throws:

```mermaid
sequenceDiagram
  participant Form as AccountFormScreen
  participant Actions as AccountFormActions
  participant Repo as AccountRepository
  participant Rates as ExchangeRateRepository
  Form->>Actions: save draft
  Actions->>Repo: save draft
  Note over Repo: pre-check currency and account type rows
  Repo-->>Actions: row id, or AccountCurrencyLockedException
  Actions-->>Form: ok id, currencyLocked, or failed
  Actions->>Rates: fetchRate for queued codes after the settle window
  Form->>Form: pop with the id, or show the inline banner
```

The save path of an account, from the form to the rate prefetch that follows it.

- `ok(accountId)` pops the form with the id. Callers may ignore it: the accounts stream refreshes reactively. The transaction form's account picker does consume it to auto-select a freshly created account.
- `currencyLocked` keeps the form open with `accountFormCurrencyLockedError`.
- `failed` covers everything else, including the repository's `CurrencyNotFoundException` and `AccountTypeNotFoundException` write-path pre-checks, and shows `errorSnackbarGeneric` inline.
- When the saved currency differs from the current default currency, the code is queued and the prefetch fires once a 30-second settle window has elapsed, so a burst of saves collapses into one round of `fetchRate` calls. The timer is cancelled when the provider disposes.

### The account's currency seeds transactions but never binds them

`accounts.currency` is a seed and a grouping key, not a constraint on the transactions recorded against the account:

- In Add mode, `TransactionFormData.displayCurrency` is initialised from the selected account's currency, and picking another account re-seeds it — unless the user has manually chosen a currency (`currencyTouched`), in which case the account swap leaves the currency alone.
- Each transaction stores its own `currency`. A transaction in another currency can be saved against the account, and `watchBalanceByCurrency` groups by **transaction** currency, merging `opening_balance_minor_units` into the account's own currency group and suppressing zero groups. An archived account still emits its balances.
- The one place the account currency is frozen is after the account is referenced: `AccountRepository.save` throws `AccountCurrencyLockedException` when the stored currency differs and `isReferenced(id)` is true (any transaction, or an active recurring rule). Re-denominating an account that already has history — or an opening balance reported under the old code — would silently restate it.

Registration of a new code and the rate cache are covered in [Money and currency](Money-and-Currency); how the form defaults its account and category in Add mode lives in [Transaction entry](Transaction-Entry).

## The manage-accounts surface is deliberately non-dismissible

`showManageAccountsSheet` builds its own adaptive container instead of going through `showAdaptiveSheet`: a modal bottom sheet with `isDismissible: false` and `enableDrag: false` at 0.75 height below 600dp, and `showDialog(useRootNavigator: false, barrierDismissible: false)` with a 480 × 560 constraint at 600dp and above. Only the leading close `IconButton` in the title row — or system back — closes it.

The reason is the three-layer stack. The create and edit routes are pushed on the root navigator *above* this surface, and the surface has to stay mounted so that `context.pop(accountId)` from the form returns to it with its scroll position intact. If the sheet were drag- or scrim-dismissible while a form sat on top: the exit animation would run underneath a still-visible form, the awaited `Future` returned by `showManageAccountsSheet` would resolve before the form popped, and the body would unmount while the post-save empty-state default-account read still needed it. The close button is the deliberate cost. `useRootNavigator: false` on the dialog keeps the dialog on the branch navigator so form routes above it keep an unambiguous back order. Do not "simplify" this into the shared adaptive sheet helper — see [UI system](UI-System) for the sibling shells and why each keeps a local threshold copy.

Inside, the layout is three fixed zones — title row, a `Flexible` state switcher, and the always-visible `Create account` CTA — so the title and CTA survive loading, error and empty states. The error placeholder offers `Retry`, which calls `ref.invalidate(accountsControllerProvider)`; its button reuses the `shoppingListScreenRetry` label rather than adding a near-duplicate key (see [Internationalization](Internationalization) for the reuse-first rule). `New` and `Edit` are fire-and-forget `context.push` calls with no type argument: the surface picks up the new row from the accounts stream, and dropping the id at the type level stops a future maintainer from trying to use it.

Row rendering needs one lookup outside `AccountsState`: `AccountTile` takes an `accountTypeLabel`, resolved per row through `accountTypeByIdProvider`, which watches `watchAll(includeArchived: true)` so an archived account's type still renders a name.

## Affordance, archive and hard delete

`AccountsController` composes four upstreams into `AccountsState`: `watchAll(includeArchived: true)`, `userPreferencesRepository.watchDefaultAccountId()`, and per account `watchBalanceByCurrency(id)` plus `watchIsReferenced(id)`. Per-row subscriptions are reconciled whenever the account set changes — stale ids are cancelled, new ids subscribed — and nothing is emitted until every account has both a balance and a reference emission. The per-row affordance is computed from that same projected state, so the swipe action matches what the user can see:

| Row state | `AccountRowAffordance` | What the row offers |
|---|---|---|
| Archived | `archive` | placeholder only; the tile renders no swipe panes and no overflow menu, so the row is reached through its body tap |
| The only remaining active account | `archiveBlocked` | archive offered as a blocked action; in the menu it is a disabled item, as a swipe it shows `accountsArchiveLastActiveBlocked` |
| Unreferenced and `opening_balance_minor_units == 0` | `delete` | confirmed hard delete |
| Unreferenced but a non-zero opening balance, or referenced | `archive` | archive |

The zero-opening-balance condition is a UI policy on top of the repository: `AccountRepository.delete` only needs "no references", so an unused account carrying a balance is offered for archive rather than deletion. In the other direction, the controller guards that depend on preferences run before any write: archiving or deleting the account that is currently the default is refused with a dialog instead of a write, and archiving the last active account is refused outright.

Archive dismisses the row into the Archived section and shows an undo snackbar; `unarchive` re-reads the row and writes it back with `isArchived: false` through `save`, treating a row that no longer exists as success. The undo action runs after the tile may already be gone, so the widget captures a `ProviderContainer` and the messenger instead of using `ref` after the await.

### Which exception blocks which action

```mermaid
flowchart TD
  S["Archive or Delete tapped on an account, account type or category row"] --> C1{"controller guard: target is the current default account, or it is the last active account and the action is Archive"}
  C1 -- yes --> X1["blocked before any write: dialog or snackbar"]
  C1 -- no --> A1{"action"}
  A1 -- Archive --> A2{"an active recurring rule references the row"}
  A2 -- yes --> A3["AccountHasRecurringRuleException or CategoryHasRecurringRuleException: snackbar, row untouched"]
  A2 -- no --> A4["is_archived set to 1: row leaves pickers, history stays"]
  A1 -- Delete --> D1{"seeded row with a non-null l10n_key"}
  D1 -- yes --> D2["refused: seeded rows are archived, never deleted"]
  D1 -- no --> D3{"a transaction, active recurring rule or shopping-list draft references the row"}
  D3 -- yes --> D4["AccountInUseException or CategoryInUseException: snackbar, row untouched"]
  D3 -- no --> D5["row hard-deleted"]
```

The order the guards run in, for accounts, account types and categories.

| Exception | Thrown by | Blocks | Recovery |
|---|---|---|---|
| `AccountInUseException` | `AccountRepository.delete` | hard-deleting an account referenced by a transaction, an active recurring rule, or a shopping-list draft | archive the account |
| `AccountHasRecurringRuleException` | `AccountRepository.archive` | archiving an account an active recurring rule points at | end or deactivate the rule, then archive |
| `AccountTypeInUseException` | `AccountTypeRepository.delete` | deleting a seeded account type, or one any `accounts` row references | archive the type |
| `CategoryInUseException` | `CategoryRepository.delete` | hard-deleting a category referenced by a transaction, an active recurring rule, or a shopping-list draft | archive the category |
| `CategoryHasRecurringRuleException` | `CategoryRepository.archive` | archiving a category an active recurring rule points at | end or deactivate the rule, then archive |
| `CategoryTypeLockedException` | `CategoryRepository.save` / `upsertSeeded` | changing `type` on a category that is already in use | create a new category instead |

Archiving is the answer because the referencing row has to keep its history: `transactions`, `recurring_rules`, `shopping_list_items` and `pending_transactions` all keep pointing at the archived row, balances keep including it, and the row drops out of the default `watchAll` (which filters `is_archived = 0`) that the pickers and the categories screen read. The manage-accounts surface is the exception: it passes `includeArchived: true` so archived accounts stay visible under their own section heading, where they are still editable. Archiving a row with an active recurring rule is the one case archiving cannot solve, because future occurrences would be generated against a hidden row — hence the dedicated recurring-rule exceptions on the archive path.

One asymmetry is deliberate and easy to trip over: `isReferenced` (and its reactive twin `watchIsReferenced`) counts transactions and active recurring rules but **not** shopping-list drafts. The draft guard exists only inside `delete`, and the same holds for `CategoryRepository`. A row can therefore display a delete affordance and still be refused, which is why the controller must map `AccountInUseException` and `CategoryInUseException` to their own outcomes and the widget must show the "in use" snackbar instead of treating the refusal as a generic failure.

## Account types

`account_types` rows carry a nullable, unique `l10n_key` as their identity, an optional `custom_name` override, an icon key, a palette index, an optional `default_currency` and a `sort_order`.

- `upsertSeeded` is the only seed-facing write: it looks up by `l10nKey`, inserts when absent, and on update rewrites the seeded fields (`icon`, `color`, `defaultCurrency`, `sortOrder`) while preserving the user-owned `customName` and `isArchived`. Its signature is named parameters, not an `AccountType`, because the seed never carries those user fields.
- `save` inserts with the caller's `l10nKey`, but on update it re-reads the stored row and keeps the stored key — the caller's value is ignored. Identity is only ever changed by the seed.
- `updateCustomName` writes `custom_name` alone; a null or whitespace-only value normalises to null, so the row goes back to the localized label resolved from `l10nKey`.
- `defaultCurrency` is pre-checked against `currencies` on every write path and throws `CurrencyNotFoundException` before SQLite can surface a constraint error.
- `archive` flips the flag and deliberately does **not** cascade to accounts of that type.
- `delete` refuses a seeded row (`l10nKey != null`) with `AccountTypeInUseException`, and refuses a type that any `accounts` row references with the same exception. Hard delete is only for unused custom types.

Read surfaces differ on purpose: the picker reads `accountTypesProvider`, i.e. `watchAll()` with archived rows excluded, while row-label lookups read `accountTypeByIdProvider` with `includeArchived: true`.

Selecting a type in the account form and creating one inline are the only account-type flows that currently have a screen call site. `showAccountTypePickerSheet` lists active types plus a footer "create new account type" tile; tapping that tile opens a nested sheet whose controller saves through `AccountTypeCreationActions.create`, which builds a custom type with `icon: 'wallet'` and `color: 10`. The nested sheet is isolated from the outer account form so a failure there cannot blow away the half-filled account, and the created type is returned to the outer form and selected. `updateCustomName`, `archive` and `delete` are repository API covered by `account_type_repository_test.dart` with no UI caller yet — that is the extension point for a manage-account-types screen.

## Categories

### Identity, renames and the display name

`categories.l10n_key` is `UNIQUE` and nullable: a seeded row has one, a user-created (or CSV-imported) category has none. `custom_name` is the optional user override. `categoryDisplayName` resolves the two — a non-blank `customName` wins, otherwise the `l10n_key` is mapped to an `AppLocalizations` entry, unknown keys fall through as the raw key so an orphaned row still renders something, and a custom row with no name renders an empty string.

- `rename(id, customName)` writes only `custom_name`, trimming the input and normalising blank or whitespace-only to null, which reverts the row to its localized default. Because the key is untouched, a locale switch re-localizes seeded categories without duplicating or orphaning anything.
- `save` throws a generic `CategoryRepositoryException` if the caller supplies a different `l10n_key` than the stored one. `upsertSeeded` is the only path allowed to write it, and it preserves an existing `custom_name` while forcing `isArchived` back to false.
- `upsertSeeded`'s update path runs the same type-lock guard as `save`, so a seed re-run cannot flip a category that is already in use.

### Create and edit: the form sheet and its pickers

`showCategoryFormSheet` is opened from the FAB, from a section's inline Add CTA (which pre-fills that section's type), or from a row tap. It holds name, icon, colour and a `CategoryType` segmented control, is wrapped in a scroll view with keyboard-inset padding, and pops on success.

- Save is enabled when an icon is chosen and the name is non-blank — except when editing a seeded row, where a blank name is allowed because `rename` stores blank as null and the localized default returns.
- Colour defaults to palette index 0 and stays there unless the user opens the colour picker, so the picker is never a required step.
- `showCategoryIconPicker` renders `kIconRegistry` keys grouped by `IconGroup`, each icon tinted with its group's palette colour. It selects a key; it never invents one, and the key (not an `IconData`) is what is written.
- `showCategoryColorPicker` renders a grid over the append-only `kCategoryColorPalette` and returns the index; the stored value is an `int` palette index resolved through `colorForIndex` at render time.
- In Edit mode the type segmented control is disabled with `categoriesFormTypeLockedHint` beneath it, and the sheet title shows the row's current display name. The same hint is the only place the type lock is explained to the user.
- Saving an edit issues at most two writes — `renameCategory` when the name changed, then `updateIconColor` when the icon or colour changed — and stops at the first failure. `updateIconColor` re-reads the row and saves it back with the new icon and colour, so neither `type` nor `l10n_key` can be reached through that path. A failure shows `errorSnackbarGeneric` in an inline banner and the sheet stays open for retry; if the sheet was closed mid-save, the result is dropped.

### Category type freezes on first use

`save` and `upsertSeeded` compare the incoming `type` with the stored one; if they differ and the row has at least one referencing transaction **or** shopping-list draft, they throw `CategoryTypeLockedException` and leave the row untouched. An unreferenced category can still be flipped — the lock is on first use, not on creation. The rule is load-bearing rather than cosmetic: a transaction has no type column, so `categories.type` supplies the expense/income sign in balance queries, charts and CSV export. The full reasoning and what a violation would restate is in [Domain invariants](Domain-Invariants).

### Affordance, archive, delete and reorder

`CategoriesController` watches `watchAll(includeArchived: false)`, splits the rows into expense and income lots, sorts each by `sortOrder` (nulls last) then display name, and pairs every row with an affordance: a row with a non-null `l10n_key` always shows **archive**, even when nothing references it; a referenced custom row shows archive; an unreferenced custom row shows delete. `CategoryTile` renders that affordance as both a `flutter_slidable` pane and an accessible trailing `IconButton` mirroring it, so the choice can be reached without the swipe gesture.

- `archive` is idempotent, refuses an active recurring-rule reference with `CategoryHasRecurringRuleException`, and is followed by an undo snackbar whose action calls `undoArchive`.
- `delete` confirms in a dialog first, then reports `inUse` when the repository throws `CategoryInUseException`. A row that is already gone counts as success.
- `reorder` writes `sort_order = index` for every id in the section inside one Drift transaction, so a failure leaves the previous order intact, and an id with no row is simply skipped.

Because both the management screen and the picker read `includeArchived: false`, archiving a category removes it from new transaction entry while leaving every historical transaction pointing at it.

## The category picker: type pushed in, or both types pulled

`showCategoryPicker(context, {CategoryType? type})` has a frozen signature that was amended to make `type` optional. The type is either pushed in by the caller or pulled as both by the sheet:

- **Pushed in.** The transaction form passes `CategoryType.expense` for shopping-list drafts, which are expense-only, and `null` otherwise; the recurring-rule form always passes `CategoryType.expense`, so its picker never lists income categories. With an explicit type the picker renders that one section, and an empty type falls to the empty-state CTA.
- **Pulled as both.** With `type == null` the sheet watches `categoriesByTypeProvider` for expense and for income, renders expense first and income below, each under its own section title, and drops a section *and its title* when that type has no categories.

The sheet carries no title of its own — only the per-type section titles — so there is no heading to keep in sync with the filter. It is view-only: no inline "new category" tile and no create FAB. When the selection is empty, the CTA pops `null`, which is indistinguishable from a dismissal, so the transaction form decides *before* opening the picker whether there is anything to pick and routes to `/settings/categories` instead. `categoriesByTypeProvider` is deliberately not `keepAlive`, so the subscription is released when the sheet closes. Archived categories are always excluded, and rows are sorted `sortOrder` then display name.

Presentation adapts at the single 600dp threshold through `showAdaptiveSheet`: a modal bottom sheet below, a constrained dialog above, the same `CustomScrollView` → `SliverGrid` body in both, five tiles per row, and a `FittedBox` that shrinks a long label instead of wrapping it so icons stay on one line.

## Deliberate one-offs: do not fold these into shared widgets

Three copies exist on purpose and are documented here so a later cleanup does not remove them:

1. **`CategorySearchTile` is a dedicated search-result row**, not a reuse of `CategoryTile`. It renders one `(category, currency)` aggregate — display name, transaction count, and a total signed by the category's type through `MoneyFormatter.formatSigned` — and navigates to `/analysis/search/:categoryId` with the query and currency as parameters. `CategoryTile` is a management row: it takes a `CategoryRowView` with a pre-computed affordance, a slidable archive/delete pane and a reorder drag handle, none of which belongs in a search result. Both still resolve their label through the shared `categoryDisplayName`.
2. **The manage-accounts surface keeps its own adaptive container** because both of its presentations must be non-dismissible, which the shared `showAdaptiveSheet` does not express, and because it needs the explicit close button described above.
3. **The transaction form's account picker renders plain `ListTile` rows** rather than `AccountTile`, since `AccountTile` expects the composed `AccountWithBalance` view, the default badge and the management actions.

## Tests that pin these flows

- Repository guards: [`account_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/account_repository_test.dart) (`AccountInUseException` for transactions and for recurring rules, archive blocked by a recurring rule, the currency lock, and the draft-only case where `delete` throws while `isReferenced` is false), [`category_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/category_repository_test.dart) (type lock, archive idempotence and recurring-rule block, seeded row not deletable, `l10n_key` mutation refused, whitespace rename, reorder rollback), [`account_type_repository_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/repositories/account_type_repository_test.dart) (seeded delete refused, stored `l10n_key` preserved on `save`, unregistered default currency rejected).
- Controllers: [`accounts_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/accounts_controller_test.dart) and [`categories_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/categories_controller_test.dart) cover the affordance matrices and every outcome variant of archive, delete, undo, create/rename/updateIconColor and reorder, including commands issued on a disposed controller.
- Widgets: [`manage_accounts_sheet_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/accounts/manage_accounts_sheet_test.dart) (the close button is the only dismissal, and the sheet shape switches at 600dp), [`manage_accounts_body_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/accounts/manage_accounts_body_test.dart), [`account_form_screen_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/accounts/account_form_screen_test.dart), [`categories_screen_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/categories/categories_screen_test.dart), and [`category_picker_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/categories/category_picker_test.dart) (dialog container on wide layouts, five tiles per row, an empty type dropping its section, 2× text scale).


<details>
<summary>Sources (20 files at <code>a32e7f4</code>)</summary>

- [`lib/data/database/tables/categories_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/categories_table.dart)
- [`lib/data/repositories/account_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_repository.dart)
- [`lib/data/repositories/account_type_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_type_repository.dart)
- [`lib/data/repositories/category_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/category_repository.dart)
- [`lib/data/repositories/repository_exceptions.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/repository_exceptions.dart)
- [`lib/ui/features/accounts/view_models/accounts_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/view_models/accounts_controller.dart)
- [`lib/ui/features/accounts/view_models/accounts_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/view_models/accounts_providers.dart)
- [`lib/ui/features/accounts/view_models/accounts_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/view_models/accounts_state.dart)
- [`lib/ui/features/accounts/views/account_form_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/account_form_screen.dart)
- [`lib/ui/features/accounts/views/account_type_picker_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/account_type_picker_sheet.dart)
- [`lib/ui/features/accounts/views/manage_accounts_body.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/manage_accounts_body.dart)
- [`lib/ui/features/analysis/search/views/category_search_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/search/views/category_search_tile.dart)
- [`lib/ui/features/categories/view_models/categories_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/view_models/categories_controller.dart)
- [`lib/ui/features/categories/view_models/categories_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/view_models/categories_state.dart)
- [`lib/ui/features/categories/views/category_display.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/views/category_display.dart)
- [`lib/ui/features/categories/views/category_form_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/views/category_form_sheet.dart)
- [`lib/ui/features/categories/views/category_picker.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/views/category_picker.dart)
- [`lib/ui/features/categories/views/category_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/views/category_tile.dart)
- [`lib/ui/features/settings/views/manage_accounts_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/manage_accounts_sheet.dart)
- [`lib/ui/features/transactions/view_models/transaction_form_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart)

</details>

# Money, currency decimals and conversion

Every amount in Ledgerly is an integer count of the currency's smallest indivisible unit. `currencies.decimals` is the single number that says how many minor units make one major unit (`2` for USD, `0` for JPY, `18` for ETH), so no row ever stores its own scale. Nothing in the money path is a `double` except one intermediate inside the formatter, and nothing outside the UI boundary produces a formatted string.

The rules themselves are stated as invariants in [Domain invariants](Domain-Invariants) and in [`docs/architecture/data-model.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/data-model.md); this page covers the mechanisms, the places that can break, and the two chains that make multi-currency work: how the default currency is chosen, and how a rate becomes a displayed number.

## Minor units and the decimals source of truth

| Concern | Owner |
|---|---|
| Storage type | `amount_minor_units`, `opening_balance_minor_units`, `draft_amount_minor_units` — SQL `INTEGER`, Dart `int` |
| Scale | `currencies.decimals` on the row for that `code` (never copied onto a transaction) |
| Formatting / parsing | `lib/core/utils/money_formatter.dart`, at the UI boundary |
| Double-free decimal I/O | `lib/core/utils/decimal_rounding.dart`, for CSV import and export |
| Rate → amount arithmetic | `lib/core/utils/currency_converter.dart` |

The `Currency` model carries `decimals` next to the display fields, with the doc comment naming the three scaling regimes the code has to survive: "2 for USD, 0 for JPY, 18 for ETH/ERC-20" ([`currency.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/models/currency.dart)). Because the scale lives on the currency row, every consumer that already holds a `Currency` can scale an amount without a lookup — which is exactly what the formatter, the keypad, and the opening-balance field rely on.

### The decimals guard on the write path

Changing a currency's `decimals` after amounts in that currency exist would silently rescale every stored row: an existing balance of `1234` would go from $12.34 to ¥1234 or to 0.000000000001234 ETH. `CurrencyRepository.upsert` therefore compares the incoming `decimals` against the stored row and throws `CurrencyDecimalsMismatchException` when they differ, writing nothing ([`currency_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/currency_repository.dart); see also [Error handling](Error-Handling)). The same call preserves `custom_name` (renames go through `updateCustomName`) and keeps the stored `sort_order` when the caller passes null, so a seed re-run cannot disturb either.

The consequence for change planning: **a currency's `decimals` is fixed once seeded**. Widening or tightening precision requires a new currency code plus a data migration, not an `upsert` of the existing row. `watchAll({includeTokens: false})` also means the seeded token flag is a read-side switch rather than a second currency table.

## Formatting at the UI boundary only

`MoneyFormatter` is the only place a minor-unit integer becomes text. Its three display entry points differ only in what they add around the number:

| Entry point | Output | Used by |
|---|---|---|
| `format` | locale-aware grouping, `currency.symbol ?? currency.code`, locale-native `-`, zero rendered at full `decimals` | balances, totals, converted lines |
| `formatSigned` | `format` plus a leading `+` for positive input; negatives and zero unchanged | Home rows, converted income lines |
| `formatForCategoryType` | income → `+`, expense → `-` (the stored amount is positive), null category → unsigned | `TransactionTile`, any category-typed list row |
| `formatBare` | grouping and decimal separator only, no symbol | inputs and summary strips that print the symbol separately |

Two implementation details matter when you touch a widget:

- **The formats are cached, and that is load-bearing.** `format` and `formatBare` share static caches keyed by `(locale, symbol, decimals)` and `(locale, decimals)` ([`money_formatter.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/money_formatter.dart#L17-L21)). Building a `NumberFormat` re-parses the locale pattern, and list rows call these on every build, so the cache turns a per-row parse into a map lookup. **Never construct a `NumberFormat` (or any equivalent formatter) per row in `build()`** — that is the exact cost the cache exists to avoid, and it is called out in `AGENTS.md` under keep-`build()`-side-effect-free. The key space is small and there is no eviction.
- **`double` exists only as the `NumberFormat.currency` intermediate, and only up to 12 decimals.** Above 12 decimals `format` and `formatBare` fall through to `_formatHighPrecision`, which splits whole and fractional digits with `BigInt`, formats the integer part through a locale `decimalPattern`, and glues the locale's decimal separator to the fraction. That is what keeps an 18-decimal token from drifting by a ULP (see the 18-decimal storage limit in [`PRD.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/PRD.md#L476-L492)).

### Parsing typed input

`MoneyFormatter.parseToMinorUnits` is the inverse for text fields: it strips the locale's grouping separator, normalises the locale decimal separator to `.`, pads the fraction to `decimals`, and returns an `int`. It **throws `FormatException` rather than rounding** when the fractional part is longer than `currency.decimals` (or when the text is not digits), and the caller decides whether to reject. `AmountMinorUnitsField` — the account opening-balance input — catches that and surfaces an inline "Whole numbers only" / "Up to N decimal places" message while reporting `null` upward so Save stays guarded ([`amount_minor_units_field.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/amount_minor_units_field.dart)).

The transaction form's calculator keypad does not go through `parseToMinorUnits`; it keeps integer operands and takes `currency.decimals` as a parameter so the same `KeypadState` drives a 0-, 2-, or 18-decimal keypad, clamping fractional entry at `decimals` ([`keypad_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/keypad_state.dart)). See [Transaction entry](Transaction-Entry) for that flow.

### The third path: CSV, where rounding is unavoidable

Exchange with the outside world receives decimals that cannot be represented exactly (the importer's comment cites Fortune City amounts like `23.6000003814697`). `decimal_rounding.dart` handles those without ever touching a `double`: `decimalStringToMinorUnits` validates a plain `^[0-9]+(\.[0-9]+)?$` string, rounds half-up **once** on the digit string to a caller-chosen `scale` (the importer passes `min(2, decimals)` for untyped rows), pads to `decimals`, and throws when the result would exceed signed 64-bit. `minorUnitsToDecimalString` is the exact inverse used by the exporter. Keep those two as the decimal-string boundary: going through `double` for the same job is what they exist to prevent.

## A transaction's currency is not its account's currency

The transaction form's display currency is user-owned. The controller invariant is stated at the top of the file: `tx.currency = displayCurrency` on save, and the account's currency only *seeds* `displayCurrency` while `currencyTouched` is false ([`transaction_form_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart)).

That produces a small but important state machine:

```mermaid
stateDiagram-v2
  [*] --> Seeded: hydration sets displayCurrency = account.currency
  Seeded --> Seeded: selectAccount re-seeds displayCurrency
  Seeded --> Touched: user picks a currency in the picker
  Touched --> Touched: selectAccount leaves displayCurrency alone
  Touched --> Touched: user picks another currency
```

Caption: how `currencyTouched` decides whether an account change may re-seed the transaction's currency.

- Changing currency when an amount is already entered is destructive, so both commands refuse unless the widget re-calls with `clearAmountOnChange` / `clearAmountOnCurrencyChange` after the user confirms; the confirmation copy is the currency-picker's own (`txCurrencyPickerChangeConfirmBody`).
- `selectCurrency` flips `currencyTouched` to `true` even when the amount was cleared, so a later account change no longer overrides the user's choice.
- Repository writes no longer require the two to match: `TransactionRepository.save` pre-checks only that the currency code exists in `currencies` and throws `CurrencyNotFoundException` otherwise ([`transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart#L500-L511)). The older mismatch exception described in `docs/solutions/logic-errors/account-transaction-currency-invariant-2026-04-25.md` is gone — the account balance query groups by transaction currency precisely so mixed-currency accounts are valid.
- An account's **own** currency still locks once it has history: `AccountRepository.save` throws `AccountCurrencyLockedException` when the stored currency would change and the account is referenced by a transaction or an active recurring rule ([`account_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_repository.dart#L164-L190)). The account form maps that to an inline error instead of a crash.

Both flows have currency pickers, and both read `selectableCurrenciesProvider` (the `currencies` table, tokens excluded):

| Flow | Picker | Behaviour |
|---|---|---|
| Account create/edit | `account_form_screen.dart` → `showCurrencyPickerSheet` | sets the account's currency; picking an account type first seeds `_currency` from the type's `defaultCurrency` |
| Transaction form | `transaction_form_screen.dart` → `showTxCurrencyPickerSheet` | same list plus a search field filtering by code or localized name; sets `displayCurrency` |

`AccountRepository.watchBalanceByCurrency` is the read side of this independence: it sums `transactions.amount_minor_units` grouped by `t.currency` with the sign taken from `categories.type`, and merges `opening_balance_minor_units` into the account's native-currency group only. A USD account with a JPY transaction therefore emits two groups, which is what [Account tiles](UI-System) and the Home summary strip consume.

## The default-currency chain

`user_preferences.default_currency` is the user's preferred display currency and the default for new accounts. It is set once from the device locale, then owned by the user, then broadcast to everything that needs it:

```mermaid
flowchart TD
  locale["LocaleService.deviceLocale"] --> mapper["defaultCurrencyForLocale()"]
  mapper --> seed["runFirstRunSeed step 6"]
  seed --> prefs["user_preferences.default_currency"]
  settings["Settings: DefaultCurrencyTile"] --> prefs
  prefs --> stream["defaultCurrency stream"]
  prefs --> boot["bootstrap reads it before runApp"]
  boot --> initial["initialDefaultCurrencyProvider"]
  stream --> fx["ExchangeRateRepository refreshAll"]
  stream --> ui["UI conversion and formatting"]
  initial --> ui
```

Caption: how the device locale becomes `default_currency`, and the two ways that value reaches the UI and the FX pipeline.

**1. Locale → first-run seed.** `runFirstRunSeed` resolves the device locale to a seeded ISO code *before* opening its transaction, seeds the 11 fiat currencies, and writes the resolved code as `default_currency` (and as the Cash account's and Cash account type's currency) in the same all-or-nothing transaction ([`first_run_seed.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/seed/first_run_seed.dart#L281-L449)). `defaultCurrencyForLocale` is deliberately narrow: `en_GB → GBP`, `zh_TW → TWD`, `zh_HK`/`zh_MO → HKD`, any other `zh_* → CNY`, any `ja_* → JPY`, everything else `USD`. `de_*`, `fr_*` and `en_CA` deliberately get USD rather than EUR/CAD — language does not imply fiat.

**2. User override in Settings.** `DefaultCurrencyTile` opens the currency picker and writes through `SettingsController.setDefaultCurrency`; a failed write surfaces the generic error snackbar. The tile is not a gate: `UserPreferencesRepository` documents that `default_currency` is a display hint and does *not* validate that the code exists in `currencies` — the cross-table concern belongs to the account and transaction repositories, which throw `CurrencyNotFoundException`.

**3. Stream plus synchronous seed.** `defaultCurrencyProvider` is a keep-alive `Stream` over `UserPreferencesRepository.watchDefaultCurrency()` (which falls back to `'USD'` when the key is absent), and `initialDefaultCurrencyProvider` carries the value bootstrap read before `runApp` ([`default_currency_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/default_currency_provider.dart); see [Bootstrap and routing](Bootstrap-and-Routing)). Widgets read the initial value and then the stream so a tile never flickers through a `'USD'` fallback on cold start — this is the same first-frame pattern as theme and locale.

**4. Downstream fan-out.** Two things consume the change: `ExchangeRateRepository` re-fetches rates for the new default, and every conversion surface re-derives its numbers. The `≈` lines, totals and chart series are all recomputed from the stream; nothing persisted is rewritten.

## Rates: how a stored rate becomes a converted amount

`exchange_rates` keeps one forward row per `(base_currency, quote_currency)` pair with a positive `rate_scaled_e9 = round(rate × 10⁹)` and a `fetched_at`. Rows are foreign → default only; no inverse rows exist, so the UI must look up exactly `'FROM→DEFAULT'`. Which pairs get fetched is not a currency-list query: `ExchangeRateDao.distinctCurrenciesAcrossAllTables()` collects distinct codes from `accounts`, `transactions` and `pending_transactions`, then `ExchangeRateRepository._doRefreshAll` drops the default currency and fetches the rest ([`exchange_rate_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/exchange_rate_repository.dart#L136-L160)). The full refresh/single-flight/startup-gating behaviour belongs to [Exchange rates](Exchange-Rates).

Two operational details worth knowing here:

- **Rates are advisory display data, never money.** A conversion never writes back to `transactions.amount_minor_units` or `transactions.currency`, which is why a bad rate corrupts a screen and not a ledger. Every fetched rate is filtered against an absolute plausible range (`1e-6 … 1e6`, rejects zero and negatives) before insert; failures are logged by exception type only, never with codes or values.
- **Nothing deletes rate rows.** The DAO exposes only watch, `upsertAll` and the cross-table distinct query. After a default-currency change the previous default's rows stay in the table; readers look up `from→default`, so those rows are simply unused until the user switches back. Do not read a populated `exchange_rates` table as "these are the pairs the UI needs".

### The arithmetic

`CurrencyConverter.convertMinorUnits` is pure integer arithmetic and the only conversion function in the app:

```
target = amount × rateScaledE9 × 10^(toDecimals − fromDecimals) / 10⁹
```

The intermediate product is `BigInt` (a $1M balance at a high rate already reaches ~10¹⁷, uncomfortably close to `int64` max), the shift is applied as a multiply or divide on the power of ten depending on its sign, and the result is **truncated toward zero** by `~/` semantics. So ¥1000 → USD is 670 minor units exactly, but $6.70 → JPY at 149.25 truncates 999.975 to 999. Rounding happens once, upstream, when the fetched `double` rate is scaled to e9 — not at the money step. The converter's own scope note says fiat only (0–8 decimals); 18-decimal token conversion has no tests and should not be assumed.

### Where the converted number appears

Each surface resolves the *default* currency's `Currency` model (falling back to a `decimals: 2`, symbol-less placeholder when metadata is still loading), looks up `'code→defaultCurrency'` in the `exchangeRatesProvider` snapshot, converts, and formats with `MoneyFormatter`. Missing rates degrade rather than guess:

| Surface | With a rate | Without a rate |
|---|---|---|
| `SummaryStrip` (Home) | unified day/month totals in the default currency | shows the unified part plus an "Unconverted" separator and per-currency groups, codes ascending ([`summary_strip.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/summary_strip.dart)) |
| `TransactionTile` (Home) | a secondary `≈ $X.XX` line under the native amount | native amount only ([`transaction_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/transaction_tile.dart)) |
| `AccountTile` (Accounts) | one converted total line, only when the account holds more than one currency and *every* foreign group has a rate | native per-currency group lines only ([`account_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/account_tile.dart)) |
| Charts | `ChartsFxStatus.convert` (identity rate `1e9` for same-currency) drives series and slice drilldown | see [Analysis charts](Analysis-Charts) |

Notice the asymmetry in the `AccountTile` rule: it requires *all* rates before showing a total, while `SummaryStrip` converts what it can and labels the rest. Both keep the original amount visible in its own currency, which is the point of the design.

## Failure modes and the tests that pin them

| If you break this | What happens | Pinned by |
|---|---|---|
| Store a `double` amount | totals, monthly summaries and balances drift | column types, `int`-only repository signatures |
| Change `currencies.decimals` for an existing code | every stored amount in that currency silently rescales | `CurrencyDecimalsMismatchException`; `test/unit/repositories/currency_repository_test.dart` |
| Round inside `parseToMinorUnits` instead of rejecting | the user's typed amount silently changes | `FormatException` on over-long fractions; `test/unit/utils/money_formatter_test.dart` (M22) |
| Construct a `NumberFormat` per row in `build()` | per-row locale pattern parse on every rebuild | the static caches in `MoneyFormatter`; `AGENTS.md` build-purity rule |
| Convert with `int` arithmetic | overflow near the sanity ceiling | `BigInt` path; `test/unit/utils/currency_converter_test.dart` |
| Persist a converted amount | the original currency and amount are lost, and FX drift rewrites history | conversion is read-side only; `docs/architecture/data-model.md` |
| Change an account's currency after transactions exist | balances stop matching their rows | `AccountCurrencyLockedException`; `test/unit/repositories/account_repository_test.dart` |
| Empty or half-populated rate table | totals fall back to per-currency groups | `SummaryStrip` "Unconverted" path; `test/integration/currency_conversion_flow_test.dart` |

Related pages: [Domain invariants](Domain-Invariants) for the rules, [Internationalization](Internationalization) for how the `locale` string passed to `MoneyFormatter` is resolved, [Error handling](Error-Handling) for the exception taxonomy, and [Exchange rates](Exchange-Rates) for the fetch pipeline.


<details>
<summary>Sources (30 files at <code>a32e7f4</code>)</summary>

- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md)
- [`docs/architecture/data-model.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/data-model.md)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/providers/default_currency_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/default_currency_provider.dart)
- [`lib/app/providers/repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)
- [`lib/core/utils/currency_converter.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/currency_converter.dart)
- [`lib/core/utils/decimal_rounding.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/decimal_rounding.dart)
- [`lib/core/utils/money_formatter.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/money_formatter.dart)
- [`lib/core/utils/transactions_csv.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/transactions_csv.dart)
- [`lib/data/database/daos/exchange_rate_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/exchange_rate_dao.dart)
- [`lib/data/database/tables/exchange_rates_table.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/tables/exchange_rates_table.dart)
- [`lib/data/repositories/account_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_repository.dart)
- [`lib/data/repositories/currency_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/currency_repository.dart)
- [`lib/data/repositories/exchange_rate_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/exchange_rate_repository.dart)
- [`lib/data/repositories/transaction_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/transaction_repository.dart)
- [`lib/data/repositories/user_preferences_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/user_preferences_repository.dart)
- [`lib/data/seed/first_run_seed.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/seed/first_run_seed.dart)
- [`lib/domain/models/currency.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/models/currency.dart)
- [`lib/domain/use_cases/csv_import_use_case.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/domain/use_cases/csv_import_use_case.dart)
- [`lib/ui/features/accounts/view_models/accounts_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/view_models/accounts_providers.dart)
- [`lib/ui/features/accounts/views/account_form_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/account_form_screen.dart)
- [`lib/ui/features/accounts/views/account_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/account_tile.dart)
- [`lib/ui/features/accounts/views/amount_minor_units_field.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/amount_minor_units_field.dart)
- [`lib/ui/features/home/views/summary_strip.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/summary_strip.dart)
- [`lib/ui/features/home/views/transaction_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/transaction_tile.dart)
- [`lib/ui/features/settings/views/default_currency_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/default_currency_tile.dart)
- [`lib/ui/features/transactions/view_models/transaction_form_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/view_models/transaction_form_controller.dart)
- [`lib/ui/features/transactions/views/currency_picker_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/currency_picker_sheet.dart)
- [`lib/ui/features/transactions/views/transaction_form_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/transaction_form_screen.dart)
- [`PRD.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/PRD.md)

</details>

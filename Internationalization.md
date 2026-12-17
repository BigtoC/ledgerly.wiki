# Internationalization and generated localizations

Ledgerly ships three real translations (English, Traditional Chinese, Simplified
Chinese) on top of Flutter's `flutter_localizations` codegen. Source strings live
as ARB files in `l10n/` at the repo root; everything under `lib/l10n/` is
generated and must never be hand-edited. Runtime locale choice is a persisted
user preference, resolved through one pure function that implements the PRD's
Chinese script/region policy.

## Source-of-truth layout

| Path | Role |
|------|------|
| `l10n/app_en.arb` | English template (`template-arb-file`), carries `@key` metadata |
| `l10n/app_zh_TW.arb` | Traditional Chinese, full key coverage |
| `l10n/app_zh_CN.arb` | Simplified Chinese, full key coverage |
| `l10n/app_zh.arb` | Bare-`zh` fallback shim, `appTitle` only (see below) |
| `lib/l10n/app_localizations.dart` + `_en.dart` / `_zh.dart` | Generated; imported as `package:ledgerly/l10n/app_localizations.dart` |
| `untranslated-messages.txt` | Generated codegen report, gitignored |

`l10n.yaml` binds the two halves: `arb-dir: l10n`, `template-arb-file: app_en.arb`,
`output-dir: lib/l10n`, `output-localization-file: app_localizations.dart`,
`output-class: AppLocalizations`, `nullable-getter: false` (so every getter is
non-nullable and call sites read `l10n.navHome`, not `l10n?.navHome`).

```mermaid
flowchart TD
    en["l10n/app_en.arb - template with @ metadata"] --> gen["flutter pub get or flutter gen-l10n, driven by l10n.yaml"]
    zh["l10n/app_zh.arb - shim, appTitle only"] --> gen
    zhCN["l10n/app_zh_CN.arb"] --> gen
    zhTW["l10n/app_zh_TW.arb"] --> gen
    gen --> out["lib/l10n/app_localizations.dart plus _en and _zh"]
    gen --> report["untranslated-messages.txt - gitignored report"]
    out --> ui["lib/ui widgets via AppLocalizations.of(context)"]
    audit["test/unit/l10n/arb_audit_test.dart"] -.-> arbSet["the four ARB files"]
```

The diagram shows the one-way string pipeline: ARB sources feed codegen, codegen
feeds the widget layer, and the audit test reads the ARB files directly rather
than the generated output.

## The `app_zh.arb` shim

`l10n/app_zh.arb` holds exactly `@@locale: "zh"` and `appTitle`
([`l10n/app_zh.arb`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/l10n/app_zh.arb)). It exists because
`flutter_localizations` refuses to generate when only region-qualified Chinese
files are present — codegen fails with
`Arb file for a fallback, zh, does not exist`. **Never delete it.**

Its presence has three consequences worth internalizing:

1. **Bare `zh` is English at runtime, by two independent mechanisms.** The
   runtime resolver maps an unspecific `zh` locale to `Locale('en')`, and the
   generated `AppLocalizationsZh` class fills every key the shim lacks from the
   English template — so loading bare `zh` would render English anyway.
2. **Extra keys in the shim would be a bug, not an improvement.** Anything added
   there would render unreviewed copy for unspecified Chinese locales; the audit
   test pins the file to the single key `appTitle`.
3. **Its untranslated list is codegen noise.** Each new English key adds one line
   to the `zh` bucket of `untranslated-messages.txt`. `l10n.yaml` redirects that
   report to a file and `.gitignore` excludes both `untranslated-messages.txt` and
   `l10n/untranslated-messages.txt`, so stdout stays quiet while the report stays
   inspectable. The `zh` bucket is the only one that ever fills — `zh_CN` and
   `zh_TW` have no gaps, which the audit test enforces.

## Generation pipeline

`pubspec.yaml` sets `flutter: generate: true`, so `flutter pub get` runs gen-l10n;
`flutter gen-l10n` is the explicit form when a key is edited without a pub get.
Generated output is three files:

- `app_localizations.dart` — abstract `AppLocalizations`, `delegate`,
  `localizationsDelegates`, `supportedLocales`, and one getter per non-metadata ARB
  key with the English value quoted in the doc comment.
- `app_localizations_en.dart` — `AppLocalizationsEn`.
- `app_localizations_zh.dart` — `AppLocalizationsZh` (bare `zh`, English-filled)
  plus `AppLocalizationsZhCn` and `AppLocalizationsZhTw`.

`supportedLocales` is `[Locale('en'), Locale('zh'), Locale('zh', 'CN'),
Locale('zh', 'TW')]`, and `localizationsDelegates` is `delegate` spread with
`material_ui`'s `GlobalMaterialLocalizations.delegates` — gen-l10n emits the
`material_ui` delegates only while `material_ui` stays a direct dependency, so
dropping that package would leave `zh_TW` / `zh_CN` apps without
`MaterialLocalizations`. See
[Dependency pins](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/dependencies.md).

Layer rules treat generated code specially and in two different ways, so neither
look should be mistaken for drift:

- `analysis_options.yaml` excludes `*.g.dart`, `*.freezed.dart`, `*.drift.dart`
  and friends but **not** `lib/l10n/`. The generated localizations are analyzed
  like hand-written code because they reference no deprecated API.
- `test/unit/architecture/layer_boundaries_test.dart` requires every `lib/` file to
  match a rule except `main.dart`, `app/providers/service_providers.dart` and the
  generated `l10n/` directory, so `lib/l10n/` files need no import rule and a new
  locale file will not fail the coverage check.

Adding or renaming an ARB key also counts as changing code generation; the
regeneration commands and the rest of the codegen surface are covered in
[Build and codegen](Build-and-Codegen).

## Locale resolution and persistence

```mermaid
sequenceDiagram
    participant Bootstrap as bootstrap.dart
    participant Prefs as UserPreferencesRepository
    participant Provider as locale_provider
    participant Material as app.dart MaterialApp.router
    Bootstrap->>Prefs: getLocale()
    Bootstrap->>Provider: override initialPreferredLocale
    Prefs-->>Provider: watchLocale stream value
    Provider->>Provider: userLocalePreference = stream value else initial
    Material->>Provider: watch userLocalePreference
    Material->>Material: locale, supportedLocales, localizationsDelegates
    Material->>Material: localeResolutionCallback calls resolveChineseLocale
```

The diagram traces the first frame: the persisted locale is read eagerly during
bootstrap so the very first frame renders in the user's language instead of
flashing English.

**Storage.** `UserPreferencesRepository` owns the `locale` key in the
`user_preferences` KV table, one of its "Locale (PRD 887–892)" methods:
`watchLocale` / `getLocale` / `setLocale`. `null` means "follow device locale" and
is what the first-run seed writes; a set value is encoded as `lang` or
`lang_COUNTRY` (`zh_TW`) and decoded back into a `Locale`. Writes go through
`SettingsController.setLocale`, which returns a `SettingsWriteOutcome` instead of
throwing; the language picker shows `errorSnackbarGeneric` when the write fails.

**Provider chain** (`lib/app/providers/locale_provider.dart`):

- `initialPreferredLocale` — `keepAlive`, declared `dependencies: const []` so
  bootstrap can override it with the eagerly-read value; default `null`.
- `userLocalePreferenceStream` — watches `userPreferencesRepositoryProvider.watchLocale()`.
- `userLocalePreference` — the stream's current value, falling back to
  `initialPreferredLocale` until the stream emits. `App` watches this provider and
  passes it to `MaterialApp.router(locale: ...)`.

**Resolution rules.** `resolveChineseLocale(preferred, supported, deviceLocale)` is
a pure function wired into `MaterialApp.router.localeResolutionCallback`; a `null`
device locale is replaced with `Locale('en', 'US')` at the call site. Given the
effective locale (`preferred ?? deviceLocale`):

- `zh` + country `TW` / `HK` / `MO`, or script `Hant` → `Locale('zh', 'TW')`.
- `zh` + country `CN` / `SG`, or script `Hans` → `Locale('zh', 'CN')`.
- `zh` with neither region nor script → `Locale('en')` (the shim is never the
  rendering locale for users).
- Non-Chinese: an explicit supported `preferred` passes through, an unsupported one
  returns `null`; when `preferred == null` the function returns `null` so Flutter
  picks the default.

**Settings surface.** The language picker offers exactly four choices — follow
system (`null`), English, `zh_TW`, `zh_CN` — with `ValueKey`s
`languageOption:system|en|zh_TW|zh_CN`. Its subtitle resolves the stored locale to
the corresponding `settingsLanguage*` string. The rest of the Settings and splash
plumbing is described in [Settings and splash](Settings-and-Splash).

**Locale-adjacent seeding.** `LocaleService.deviceLocale` exposes the raw platform
locale string (`Platform.localeName`, falling back to `en_US` when the lookup
throws), and the first-run seed uses it only for the locale → default-currency
policy (`en_GB` → GBP, `zh_TW` → TWD, `zh_HK`/`zh_MO` → HKD, other `zh` → CNY, `ja`
→ JPY, everything else → USD). It never affects UI language, which the seed pins
to `null`.

## Display names for seeded rows

Seeded categories, account types and currencies store a stable l10n key, and the
display name is resolved per render — so a translated row follows the current
locale without any DB write. The pattern (`custom_name` wins, else the key) is
implemented three times:

- `categoryDisplayName` / `categoryDisplayNameForKey` — switch over
  `category.food`, `category.income.salary`, … to `AppLocalizations` getters.
- `accountTypeDisplayName` / `accountTypeDisplayNameForKey` — `accountType.cash`,
  `accountType.investment`.
- `currencyDisplayName` — switch over `name_l10n_key` values (`currency.usd`, …),
  falling back to the ISO code.

Invariants that keep this working:

- **A rename never touches the key.** `CategoryRepository.rename` writes only the
  `custom_name` column (every other column absent from the companion, so the
  UPDATE leaves them alone), and `AccountTypeRepository.updateCustomName` documents
  the same guarantee for `l10n_key`. Clearing the override (`null` or
  whitespace-only) restores the localized label.
- **Unknown keys degrade, they do not crash.** An unrecognized `l10n_key` falls
  through to the raw key string so orphaned rows still render; a row with neither
  `custom_name` nor `l10n_key` renders an empty string.
- **User input is never translated.** A renamed category shows the user's text in
  every locale, matching the PRD rule; the `accounts` table has no `l10n_key`
  column at all, so the seeded Cash account name is an English literal.
- **These keys are DB data, not code.** `l10n_key` strings stored in the database
  are in the "references grep can't see" list, which is why the key identity rules
  live in [Domain invariants](Domain-Invariants).

## Number and date formatting

Localized formatting goes through `intl` rather than ARB strings.
`bootstrap.dart` initializes the `intl` date symbols for `en_US`, `zh_TW` and
`zh_CN` before the first `DateFormat` call, and `MoneyFormatter` / the date helpers
format against a locale string (`'en_US'`, `'zh_TW'`, `'zh_CN'`) with per-locale
caches. Plural and placeholder keys carry their `@key` metadata blocks not only in
`app_en.arb` but mirrored in `app_zh_TW.arb` / `app_zh_CN.arb`, which is what gives
the generated plural getters the right signature per locale.

## Tests that guard strings

| Suite | What it locks down |
|-------|--------------------|
| `test/unit/l10n/arb_audit_test.dart` | Four ARB inventory assertions (below) |
| `test/unit/utils/resolve_chinese_locale_test.dart` | The 11-case resolution matrix: `zh_TW`/`HK`/`MO`, `zh_CN`/`SG`, bare `zh`, `zh_Hant`, non-Chinese passthrough, unsupported preference |
| `test/unit/l10n/category_labels_l10n_test.dart`, `account_type_labels_l10n_test.dart` | Seeded `l10n_key` → localized label, plus the unknown-key fall-through |
| `test/unit/l10n/cloud_backup_l10n_test.dart`, `period_picker_l10n_test.dart`, `analysis_redesign_l10n_test.dart`, `drilldown_l10n_test.dart` | Every string of a slice, in `en` / `zh_TW` / `zh_CN`, asserted against the spec's wording |
| `test/widget/features/settings/settings_screen_test.dart` (SS06b) | Picking `zh_TW` calls `setLocale(Locale('zh', 'TW'))` exactly once |

The audit test is the fastest rejector of a rogue ARB edit: it parses all four
files as plain JSON with no widget pumps and no Flutter binding, and asserts

1. every non-metadata key in `app_en.arb` exists in `app_zh_TW.arb` and
   `app_zh_CN.arb`;
2. neither Chinese file contains a key absent from `app_en.arb`;
3. `app_zh.arb` has exactly one non-metadata key, `appTitle`;
4. `app_en.arb`'s key set equals the hard-coded `_expectedEnKeys` registry, in
   both directions.

Assertion 4 is the one that catches careless additions — the registry is
exhaustive, so a new key must be registered there with a plan reference.
The per-slice `*_l10n_test` files complement it: they load
`AppLocalizations.delegate` (or `lookupAppLocalizations`) per locale and compare
literal strings, so a key that exists but was left in English still fails. The
wider test layout is described in [Test strategy](Test-Strategy).

## Adding a key correctly

1. Add the string to `l10n/app_en.arb` with its `@key` metadata block (description,
   plus `placeholders` for parameters or plurals).
2. Add the translation to `l10n/app_zh_TW.arb` and `l10n/app_zh_CN.arb`, mirroring
   the `@key` placeholder metadata in each file that uses the key.
3. Do **not** add it to `l10n/app_zh.arb` — that file stays at `appTitle`.
4. Register the key in `_expectedEnKeys` in
   `test/unit/l10n/arb_audit_test.dart`, next to its group with a comment naming
   the plan or spec it came from.
5. Run `flutter gen-l10n` (or `flutter pub get`) and read the resulting
   `untranslated-messages.txt` entry for `zh` as expected noise, not a failure.
6. If the slice has one, extend its `*_l10n_test` file with the new string in all
   three locales.


<details>
<summary>Sources (31 files at <code>a32e7f4</code>)</summary>

- [`.gitignore`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/.gitignore)
- [`analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/analysis_options.yaml)
- [`docs/architecture/dependencies.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/dependencies.md)
- [`l10n.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/l10n.yaml)
- [`l10n/app_en.arb`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/l10n/app_en.arb)
- [`l10n/app_zh_CN.arb`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/l10n/app_zh_CN.arb)
- [`l10n/app_zh_TW.arb`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/l10n/app_zh_TW.arb)
- [`l10n/app_zh.arb`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/l10n/app_zh.arb)
- [`lib/app/app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/app.dart)
- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/providers/locale_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/locale_provider.dart)
- [`lib/core/utils/date_helpers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/date_helpers.dart)
- [`lib/data/repositories/account_type_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/account_type_repository.dart)
- [`lib/data/repositories/category_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/category_repository.dart)
- [`lib/data/repositories/user_preferences_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/user_preferences_repository.dart)
- [`lib/data/seed/first_run_seed.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/seed/first_run_seed.dart)
- [`lib/data/services/locale_service.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/services/locale_service.dart)
- [`lib/l10n/app_localizations_zh.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/l10n/app_localizations_zh.dart)
- [`lib/l10n/app_localizations.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/l10n/app_localizations.dart)
- [`lib/ui/features/accounts/views/account_type_display.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/account_type_display.dart)
- [`lib/ui/features/accounts/views/currency_display.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/accounts/views/currency_display.dart)
- [`lib/ui/features/categories/views/category_display.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/views/category_display.dart)
- [`lib/ui/features/settings/view_models/settings_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/settings_controller.dart)
- [`lib/ui/features/settings/views/language_selector.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/language_selector.dart)
- [`pubspec.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/pubspec.yaml)
- [`test/unit/l10n/account_type_labels_l10n_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/l10n/account_type_labels_l10n_test.dart)
- [`test/unit/l10n/arb_audit_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/l10n/arb_audit_test.dart)
- [`test/unit/l10n/category_labels_l10n_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/l10n/category_labels_l10n_test.dart)
- [`test/unit/l10n/cloud_backup_l10n_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/l10n/cloud_backup_l10n_test.dart)
- [`test/unit/utils/resolve_chinese_locale_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/resolve_chinese_locale_test.dart)
- [`test/widget/features/settings/settings_screen_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/settings/settings_screen_test.dart)

</details>

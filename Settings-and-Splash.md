# Settings, preferences and the splash gate

Every shell-level choice in Ledgerly — theme, language, default currency, the splash page, the cloud-backup cadence — lives as one row per key in the `user_preferences` Drift table. Nothing is stored in `SharedPreferences`, no controller touches the DAO directly, and no widget reads the database: [`UserPreferencesRepository`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/user_preferences_repository.dart) is the only gateway, and it hands out typed watchers and setters over JSON-encoded strings.

This page covers four things that share that store: the repository's data contract, the `SettingsController` command pattern that sits on top of it, the splash gate that decides whether `SplashScreen` is ever built, and the splash timer/template rules that compute what the splash actually draws.

## One store: the `user_preferences` table and repository

`UserPreferences` is a two-column table (`key` primary key, `value` text). The DAO ([`user_preferences_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/user_preferences_dao.dart)) is a deliberately dumb SQL wrapper: it reads and writes raw strings and exposes `watch(key)` as `watchSingleOrNull()`, emitting `null` for a missing key. All encoding, decoding, defaults and typing belong to the repository, which keeps the DAO usable for cross-table work (the first-run seed, backup staging) without dragging typed models in.

The repository's contract, stated in its header and enforced by the shared codec helpers (`_readJson`, `_writeJson`, `_watchJson`, `_decodeRaw`):

- **Every value is JSON-encoded, scalars included** — `true` is stored as the string `"true"`, `'light'` as `"\"light\""`, `42` as `"42"`. The DAO never inspects a value; the repository owns `jsonEncode` / `jsonDecode`.
- **A missing key resolves to the caller-supplied default**, never to an implicit write. `watchX()` streams do not seed a default on first subscribe.
- **Actively corrupted state is loud, absent state is quiet.** A value that fails to parse, or parses but cannot be coerced into the typed shape (for example `'"purple"'` for `theme_mode`), raises `PreferenceDecodeException`, which carries the key, the raw string and the cause and extends the shared `RepositoryException` so callers can handle it alongside other typed repository failures. A `null` row just yields the default.
- **No business validation.** The repository does not check that `default_currency` exists in `currencies`; that cross-table concern belongs to the account and transaction repositories. `default_currency` is a display hint here.

A fixed key registry (private `_k…` constants whose values are the stored literals) covers the whole surface:

| Group | Keys | Typed value / default |
| --- | --- | --- |
| Theme | `theme_mode` | `ThemeMode`, default `ThemeMode.light`; a stored `"system"` is read back as light |
| Locale | `locale` | `Locale?`, encoded `ll` or `ll_CC`, default `null` = follow device |
| General | `default_currency`, `default_account_id` | `String` (default `'USD'`), `int?` (default `null` = last-used account) |
| First run | `first_run_completed` | `bool`, default `false` |
| Splash | `splash_enabled`, `splash_start_date`, `splash_display_text`, `splash_button_label` | `bool` (default `true`), nullable ISO-8601 string, `String` (default `kDefaultSplashDisplayText`), `String` (default `kDefaultSplashButtonLabel`) |
| Cloud backup | `backup_frequency`, `last_backup_at`, `pending_backup_at`, `device_id`, `backup_account_email` | `BackupFrequency` (default `.off`), two UTC ISO-8601 dates, two nullable strings |

Renaming a key is a schema migration — the string literal is the persisted identity, not the Dart identifier. See [Google Drive backup](Google-Drive-Backup) for what consumes the backup keys.

### Seed defaults and repository defaults must not drift

The first-run seed writes eight keys (theme, locale, default currency, default account, and the four splash keys) after creating the default account; splash is seeded as `enabled = true`, `start_date = null`, `display_text = kDefaultSplashDisplayText`, `button_label = kDefaultSplashButtonLabel` ([`first_run_seed.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/seed/first_run_seed.dart)). Those two splash constants are declared in the repository file and imported by the seed *and* used as the repository's fallback for a missing key. The reason is spelled out in the source comment: if the seed literal and the fallback ever diverged, a fresh install would show one string while a wipe-and-reseed would show another.

The seed is idempotent through `getFirstRunComplete()` / `markFirstRunComplete()` rather than through a method on the repository — the KV concern and the cross-table orchestration stay separate. All of this runs during bootstrap, before the first frame; see [Bootstrap and routing](Bootstrap-and-Routing).

## Preferences feed the shell, not the settings screen alone

Each preference has exactly one or two readers, which is why editing a value anywhere is immediately visible everywhere:

| Preference | Reader(s) | Effect |
| --- | --- | --- |
| `theme_mode` | `themeModeStream` → `themeMode` provider | `MaterialApp.themeMode` |
| `locale` | `userLocalePreferenceStream` → `userLocalePreference` | `MaterialApp.locale` and the `resolveChineseLocale` callback (see [Internationalization](Internationalization)) |
| `default_currency` | `defaultCurrency` provider, `SettingsController`, FX pipeline | Account/transaction display currency and the FX quote direction (see [Money and currency](Money-and-Currency)) |
| `splash_enabled`, `splash_start_date` | `SplashGateSnapshot` (router) and `SplashController` | Whether `/splash` is reachable, and the day counter |
| `splash_display_text`, `splash_button_label` | `SplashController` | Splash body text and CTA label |
| `backup_*`, `device_id`, `last_backup_at` | `BackupController`, Settings backup tile | Automatic backup cadence and overdue subtitle |

The theme, locale and default-currency providers all follow the same first-frame pattern: a scope-overridable `initial…Provider` that bootstrap overrides with the eagerly-read value, plus a stream provider, with the public provider falling back to the initial value when the stream has not emitted yet. That removes the "USD flash" and theme flicker on cold start; the widget still receives a synchronous value.

## The SettingsController pattern: streams in, outcomes out

[`SettingsController`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/settings_controller.dart) is a Riverpod `@Riverpod(dependencies: [userPreferencesRepository])` class whose `build()` returns a `Stream<SettingsState>`. It never polls and never holds mutable UI state of its own:

- **Reads are composed, not requested.** A plain `_SettingsComposer` object subscribes to the seven preference streams (theme, locale, default currency, splash enabled, splash start date, splash display text, splash button label) and only emits `SettingsState.data(...)` once *every* upstream has produced at least one value — so the settings UI never paints a half-populated form. Subsequent emissions re-project the latest tuple. The composer is a plain class rather than a closure precisely so `ref.onDispose` can cancel all seven subscriptions deterministically.
- **Upstream failures surface as state.** Any stream error (typically a `PreferenceDecodeException` from a corrupted cell) is forwarded as `SettingsState.error(error, stack)`, which `SettingsScreen` renders as its error surface rather than crashing the tab.
- **Widgets never call the repository.** Every mutation goes through a named command — `setThemeMode`, `setLocale`, `setDefaultCurrency`, `setSplashEnabled`, `setSplashStartDate`, `setSplashDisplayText`, `setSplashButtonLabel` — and each one returns a typed `SettingsWriteOutcome`. All seven funnel through a single `_write(command, write)` boundary that reads the repository, awaits the write inside one `try`, and maps *any* failure (today only a Drift write error) to `SettingsWriteOutcome.failed()` while logging the exception type alone. **No command throws**; callers switch on `SettingsWriteOk` / `SettingsWriteFailed`.
- **The repository stream — not the command result — drives the UI.** A successful write returns `.ok()` and then the Drift stream re-emits, re-projecting `SettingsState.data` with the stored value. A failed write leaves the control on the stored value, and widgets show `errorSnackbarGeneric`. Splash text fields are the exception that proves the rule: they keep the typed text so the next submit retries.

`SettingsState` is a Freezed sealed union with only two variants — `data` and `error` — and deliberately no `empty`/loading-forever variant, because bootstrap's first-run seed guarantees the preference rows exist before the Settings tab can be rendered.

### Seed defaults are projected back to `null`

At the repository layer `splash_display_text` and `splash_button_label` are non-nullable strings that fall back to the seed literals. That is exactly the wrong shape for a form: the user must be able to tell "I left it at the default" from "I typed the default literal". So the composer normalizes both back to `null` in the projected state whenever they equal `kDefaultSplashDisplayText` / `kDefaultSplashButtonLabel`, and the write path does the mirror image — `setSplashDisplayText` and `setSplashButtonLabel` replace empty or whitespace-only input with the corresponding seed default before writing. The settings widget then renders the *localized* default as a hint/placeholder (`splashEnter` for the button, `settingsSplashDisplayTextHint('{date}', '{days}')` for the text) instead of echoing the English seed literal.

The text fields persist on **submit or focus-out**, not per keystroke, which avoids churning the Drift stream on every character ([`splash_settings_section.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/splash_settings_section.dart)). A local `TextEditingController` is synced from the incoming value in `didUpdateWidget` only when the incoming value actually differs from what was last written, so upstream edits (a reset, another path) still land without clobbering mid-edit typing. A `_writing` guard prevents the keyboard action plus its focus-out from writing the same text twice, and `_lastSynced` is updated *only* after a `.ok()` outcome — so a failed write is retried on the next submit and a `SettingsWriteFailed` shows the generic snackbar.

## Changing the default currency triggers FX refresh and conversion

`setDefaultCurrency` looks like the smallest command in the controller, but it has the widest blast radius: the write lands in `user_preferences`, the repository stream re-emits, and two independent pipelines react.

1. **Rates are refetched.** `exchangeRateRepositoryProvider` ([`repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)) bridges `defaultCurrencyProvider` into a `StreamController` (Riverpod 3 removed `.stream`) and passes it to `ExchangeRateRepository`, whose constructor subscribes immediately. Every emission calls `refreshAll(code)`, which fetches rates for every currency in use *against* the new default. The single-flight guard means a rapid `USD → EUR → USD` toggle ends with one EUR fetch and one USD fetch rather than three overlapping requests, and only forward pairs (`foreign → default`) are stored. See [Exchange rates](Exchange-Rates) for the network side, schema and plausible-range validation.
2. **Displayed amounts reconvert.** UI tiles watch the `exchangeRates` map (`from→to` → scaled-e9 integer) and the `defaultCurrency` provider, and convert at render time — e.g. `TransactionTile` looks up `'${txCurrency.code}→$defaultCurrency'` and renders the converted amount only when the transaction currency differs from the default. The charts slice derives its FX status from the same repository. Details of the conversion and formatting rules live in [Money and currency](Money-and-Currency).

`App` also force-instantiates `exchangeRateRepositoryProvider` on build so the listeners register even if the user never opens a screen that reads rates, and post-first-frame work (the app-update check, the automatic backup) awaits `startupRefresh`.

## The Settings screen and the About page

[`SettingsScreen`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/settings_screen.dart) is a `CustomScrollView` of `SettingsSection` slivers, all fed from the single projected `SettingsState.data` plus a few independent providers:

1. **Appearance** — theme segmented control and language selector.
2. **General** — manage accounts, default currency tile, manage categories (`/settings/categories`), recurring rules.
3. **Data management** — CSV import, export, Google Drive backup (with a subtitle derived from `backupFrequency` + `backupLastBackupAt`: "no backup yet", or "N days overdue" once the gap reaches twice the cadence), pending transactions (red badge while any row awaits approval).
4. **Splash** — the `SplashSettingsSection` described below.
5. **Footer** — the version string `v{version}+{buildNumber}` rendered as a tap target that pushes `/settings/about`, plus a `NewVersionBadge` when an update is available.

The backup subtitle is computed defensively: a loading or failed backup stream yields `null` and the tile renders no subtitle, so a corrupted preference row cannot break the whole Settings tab.

The **About page** ([`about_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/about_screen.dart)) is reached from that footer via `/settings/about`, registered under the `/settings` route with `parentNavigatorKey: _rootNavigatorKey` so it covers the bottom navigation. It is a `WebView` (`WebViewController`, JavaScript unrestricted) pointed at `https://github.com/BigtoC/ledgerly`, showing a spinner until `onPageFinished`, with an app-bar action that hands the same URL to the system browser; if launching the browser fails it falls back to a snackbar. It reads no preferences and holds no state beyond `_loading`.

## The splash gate: read synchronously by the router

The splash route is gated **from above** the widget tree. `SplashGateSnapshot` ([`splash_redirect_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/splash_redirect_provider.dart)) exists solely to bridge Drift's reactive streams to go_router's synchronous `redirect:` callback:

- It is a `ChangeNotifier` holding exactly two fields, `splashEnabled` and `splashStartDate`.
- `bindTo(ref, repo)` subscribes to `repo.watchSplashEnabled()` and `repo.watchSplashStartDate()` and registers `ref.onDispose` to cancel both subscriptions and dispose the notifier.
- Both `updateEnabled` and `updateStartDate` **return early when the value is unchanged**, so a duplicate Drift emission does not notify listeners and the router does not re-run its redirect for nothing. (Transitioning a non-null start date back to `null` *is* a change and does notify.)

Two facts make this safe at launch. First, bootstrap step 5 eagerly reads `getSplashEnabled()` and `getSplashStartDate()` from the same repository, and step 7 overrides `splashGateSnapshotProvider` with a snapshot constructed from those values and bound to the live streams — so the very first frame already carries the persisted gate, with no loading window in which the wrong route could be chosen. Second, `SplashGateSnapshot` is also the first-frame start-date source for the splash UI: `SplashController` and `SplashScreen` read `snapshot.splashStartDate` synchronously and only fall back to it when the live stream has not emitted.

`router` watches the gate, sets it as `refreshListenable`, and its redirect contains the entire gate policy ([`router.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart)):

```dart
if (!gate.splashEnabled) {
  if (state.matchedLocation == '/' ||
      state.matchedLocation == '/splash') {
    return '/home';
  }
  return null;
}
if (state.matchedLocation == '/') return '/splash';
return null;
```

Two consequences worth internalising:

- **A splash-disabled launch never constructs `SplashScreen` at all.** `/` resolves straight to `/home`; no widget builds, no `SplashController` subscribes, no `{days}` maths runs. This is the guarantee tests assert as "`splashEnabled=false: / → /home`".
- **Toggling the switch in Settings does not navigate the user.** Because the redirect only redirects `/` and `'/splash'`, changing `splash_enabled` while the user is on `/settings` merely re-runs the redirect, which returns `null` for that location. The change takes effect on the next launch (or on any explicit navigation to `/splash`).

```mermaid
flowchart TD
    A["user_preferences row changes"] --> B["UserPreferencesRepository.watchSplashEnabled"]
    B --> C["SplashGateSnapshot.updateEnabled"]
    C --> D{"value actually changed"}
    D -- no --> Z["no notification, no redirect"]
    D -- yes --> E["ChangeNotifier notifies refreshListenable"]
    E --> F["GoRouter re-runs redirect for current location"]
    F --> G{"gate.splashEnabled"}
    G -- false --> H["root and splash route to home"]
    G -- true --> I["root routes to splash"]
    H --> J["SplashScreen never builds"]
```

Caption: how a `splash_enabled` change reaches the router redirect, and why a disabled launch skips `SplashScreen` entirely.

## Splash rendering: timer, template, and the always-visible date

[`SplashController`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/splash/view_models/splash_controller.dart) is where all splash text work happens — substitution and the date guarantee are explicitly *not* in the widget's `build()`. Its `build()` is an `async*` that watches the repository, the injectable `splashClock` (`DateTime Function()`, overridden in tests for deterministic day counts), and `userLocalePreference`, then combines `watchSplashStartDate`, `watchSplashDisplayText` and `watchSplashButtonLabel` into a 3-tuple via a local `_combine3` that emits once each source has produced a value. Locale falls back to `'en_US'` when no preference is set.

On each emission:

- `startDate` is the streamed value, or the first-frame snapshot value when the stream has not emitted yet. If it is still `null`, the controller yields `SplashState.loading()` — but the *screen* has already handled that case before ever consulting the controller (see below).
- `dayCount = DateHelpers.daysBetween(startDate, now)`. The count is **never clamped**: a future start date produces a negative count, which is the documented behaviour, not a bug.
- `template = _resolveTemplate(rawText)`, then `DateHelpers.applySplashTemplateSegments(template:, startDate:, now:, locale:)` produces the segments.
- `buttonLabel` is passed through verbatim.

`setStartDate(DateTime)` is the only command on this controller (the Settings screen owns ongoing edits). Like the settings commands it never throws: it returns `SetSplashStartDateOutcome.ok()` or `.failed()`, and the launch-time prompt shows the generic snackbar on failure.

`DateHelpers.daysBetween` computes the difference between the two local midnights converted to UTC milliseconds and **rounds** to the nearest day, rather than using `Duration.inDays` (which is off by a day across a DST boundary). This is the same day-bucketing anchor the Home list uses; the `startOfDay` / `startOfWeek` / `startOfMonth` / `startOfYear` / `isoWeekNumber` helpers live alongside it in [`date_helpers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/date_helpers.dart).

### The template rules

`_resolveTemplate` is the single place where the "the date is always shown" invariant is enforced. The substitution helper underneath is a pure rewriter and knows nothing about that rule.

1. Empty or whitespace-only input falls back to the seed default `'On {date} start using Ledgerly'`.
2. A non-empty template that already contains `{date}` passes through unchanged — a user-positioned `{date}` (e.g. `'budget started {date}'`) is preserved, with nothing prepended.
3. A non-empty template missing `{date}` gets `'{date} '` **prepended**, so `'My budget journey'` renders as the rainbow date followed by `' My budget journey'`. The date can be deleted from the field but it cannot vanish from the splash.

```mermaid
flowchart TD
    T["splash_display_text from repository"] --> E{"trim empty"}
    E -- yes --> D1["seed default 'On {date} start using Ledgerly'"]
    E -- no --> C{"contains {date}"}
    C -- yes --> P["pass through unchanged"]
    C -- no --> Q["prepend '{date} '"]
    D1 --> S["applySplashTemplateSegments"]
    P --> S
    Q --> S
    S --> R["plain segments plus isDate segments"]
    R --> W["Text.rich, isDate segments as inline rainbow span"]
```

Caption: template resolution — the only place the always-show-the-date guarantee is enforced — followed by segmentation.

### Segments, `{days}`, multi-line text and the inline rainbow

`DateHelpers.applySplashTemplateSegments` returns `List<SplashTextSegment>`, where `SplashTextSegment` is a record `({String text, bool isDate})`. It walks the template once:

- `{date}` flushes the pending plain buffer and emits a segment with `isDate: true` whose text is `formatDisplayDate(startDate, locale)` (`DateFormat.yMMMd`, cached per locale — `Apr 21, 2026` in `en_US`, `2026年4月21日` in `zh_TW`).
- `{days}` is substituted **inline into the enclosing plain segment** using `NumberFormat.decimalPattern(locale)`, so 9,000+ day counts pick up locale grouping and the day count is never rainbow-highlighted.
- Any other `{…}` token — including `{daysx}`, `{DAYS}` and `{Date}` — passes through unchanged; matching is literal and case-sensitive.
- An empty template short-circuits to an empty list, and empty plain runs at segment boundaries are never emitted, so two adjacent `{date}` replacements do not produce a zero-length plain segment between them.

Multi-line templates are supported end to end: the settings field for the display text is `multiline: true` (`maxLines: null`, `TextInputType.multiline`, no `done` action), the string is persisted verbatim including `\n`, and the splash renders it through `Text.rich`, which honours newlines — so the day count, the text and the Enter button reflow inside a `SingleChildScrollView` instead of pushing the CTA off screen at large text scales.

[`splash_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/splash/views/splash_screen.dart) then renders segment by segment: `isDate: true` segments become a `WidgetSpan` (baseline-aligned) wrapping a `SplashRainbowGradientText`, and plain segments become ordinary `TextSpan`s. The previously separate gradient-date widget has been removed, so the date appears exactly once, inside the customizable sentence, and inline rather than on its own line.

### Screen states

`SplashScreen` consults the start date *before* the controller, mirroring the controller's own snapshot fallback: `ref.watch(splashStartDateProvider).value ?? snapshot.splashStartDate`. That yields three render paths for the one `/splash` route (no separate state-machine branch):

- **No start date yet** → `_LaunchTimeStartDatePrompt`, a full-screen sun background with a single "Set start date" button. It opens `showDatePicker` seeded with the injected clock, writes via `SplashController.setStartDate`, and on `.ok()` lets the stream re-emit into the day-counter view on the same route; on `.failed()` it shows the generic snackbar and keeps the prompt.
- **Data** → sun background, `SplashDayCount`, the segmented display text, and `SplashEnterButton`.
- **Error or still loading** → an error surface (icon only) or a white spinner respectively.

`/splash/preview` is a second, top-level route that builds the same widget with `previewMode: true`, which makes the Enter button pop back to Settings instead of navigating to `/home`. It is reached from the "Preview splash screen" tile in the splash settings section, and it exists because the preview must cover the bottom navigation.

## Splash settings controls

`SplashSettingsSection` renders the four splash controls plus the preview tile. The `enabled` switch is always visible; **when it is off, the start-date row, the display-text field, the button-label field and the preview tile are all hidden** — a disabled splash has no settings to configure. Each control calls the matching `SettingsController` command, switches on the returned `SettingsWriteOutcome`, and shows the generic error snackbar on `.failed()`. See [Error handling](Error-Handling) for the snackbar conventions.

## Tests worth knowing

- `test/unit/utils/splash_template_substitution_test.dart` pins the segment contract: default template → three segments with only the date marked `isDate`; `{days}` inline as plain text; repeated `{date}` all rainbow; `{daysx}` / `{DAYS}` / `{Date}` untouched; unknown `{foo}` preserved; future start date yielding `-9 days`; locale grouping for large counts.
- `test/unit/controllers/splash_controller_test.dart` pins the auto-prepend rule (`C10`: `'My budget journey'` → rainbow date + `' My budget journey'`; `C11`: an existing `{date}` is not prefixed), the empty/whitespace fallback to the default, the `zh_TW` date format, and `setStartDate` writing through the repository.
- `test/unit/controllers/settings_controller_test.dart` pins the outcome contract: every command returns `.ok()` on success, whitespace-only splash text/label normalizes to the seed default, every command maps a repository throw to `.failed()` without throwing, state re-emits on upstream changes, and an upstream error surfaces as `SettingsState.error`.
- `test/unit/providers/splash_gate_snapshot_test.dart` pins the duplicate-value no-op guard and that the provider binds both repository streams.
- `test/unit/app/router_test.dart` pins the gate: `splashEnabled=true` sends `/` to `/splash`; `splashEnabled=false` sends both `/` and `/splash` to `/home`.
- `test/widget/features/settings/splash_settings_section_test.dart` pins the field contract (multiline keyboard, save on submit/focus-out, failed write retried on next submit) and `test/widget/features/splash/splash_screen_test.dart` pins the prompt write path, the Enter navigation and the error surface.


<details>
<summary>Sources (24 files at <code>a32e7f4</code>)</summary>

- [`lib/app/bootstrap.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/bootstrap.dart)
- [`lib/app/providers/repository_providers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/repository_providers.dart)
- [`lib/app/providers/splash_redirect_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/splash_redirect_provider.dart)
- [`lib/app/router.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart)
- [`lib/core/utils/date_helpers.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/utils/date_helpers.dart)
- [`lib/data/database/daos/user_preferences_dao.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/database/daos/user_preferences_dao.dart)
- [`lib/data/repositories/exchange_rate_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/exchange_rate_repository.dart)
- [`lib/data/repositories/user_preferences_repository.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/repositories/user_preferences_repository.dart)
- [`lib/data/seed/first_run_seed.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/data/seed/first_run_seed.dart)
- [`lib/ui/features/home/views/transaction_tile.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/transaction_tile.dart)
- [`lib/ui/features/settings/view_models/settings_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/settings_controller.dart)
- [`lib/ui/features/settings/view_models/settings_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/view_models/settings_state.dart)
- [`lib/ui/features/settings/views/about_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/about_screen.dart)
- [`lib/ui/features/settings/views/settings_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/settings_screen.dart)
- [`lib/ui/features/settings/views/splash_settings_section.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/splash_settings_section.dart)
- [`lib/ui/features/splash/view_models/splash_controller.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/splash/view_models/splash_controller.dart)
- [`lib/ui/features/splash/view_models/splash_state.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/splash/view_models/splash_state.dart)
- [`lib/ui/features/splash/views/splash_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/splash/views/splash_screen.dart)
- [`test/unit/app/router_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/router_test.dart)
- [`test/unit/controllers/settings_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/settings_controller_test.dart)
- [`test/unit/controllers/splash_controller_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/controllers/splash_controller_test.dart)
- [`test/unit/providers/splash_gate_snapshot_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/providers/splash_gate_snapshot_test.dart)
- [`test/unit/utils/splash_template_substitution_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/utils/splash_template_substitution_test.dart)
- [`test/widget/features/settings/splash_settings_section_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/features/settings/splash_settings_section_test.dart)

</details>

# UI system: theme, adaptive primitives and text scale

Everything shared by more than one feature slice lives in `lib/ui/core/`, and nowhere else. It is two folders: `theme/` (`app_theme.dart`, `color_schemes.dart`, `analysis_colors.dart`) and `widgets/` (`adaptive_shell.dart`, `adaptive_sheet.dart`, `confirm_dialog.dart`, `undo_snack_bar.dart`, `redirect_to_center.dart`). `lib/core/` holds **no widgets** — only pure helpers such as `MoneyFormatter`, `DateHelpers` and `kUndoWindow`. Per-slice display and l10n helpers (`categoryDisplayName`, `accountTypeDisplayName`, the currency label helpers) stay in their feature slice's `views/` folder, because they are l10n string functions, not shared widgets ([layer boundaries](Layer-Boundaries)).

Two conventions apply to every file in this area:

- Import `package:material_ui/material_ui.dart`, and `package:cupertino_ui/cupertino_ui.dart` when a Cupertino type is needed — never the deprecated `package:flutter/material.dart`. Ledgerly ships on Flutter 3.50, where `flutter/material.dart` is deprecated; sample code in the agent skills that imports it does not apply.
- The theme is as constrained as `lib/core/`: the `theme_stays_pure` rule in `import_analysis_options.yaml` bans `lib/ui/core/theme/**` from importing anything under `data/`, `domain/` (except `domain/models/`), `app/`, or `ui/` outside its own folder.

## Theme

`lightTheme` and `darkTheme` in `lib/ui/core/theme/app_theme.dart` are both built by one private `_base(scheme, analysisColors)` that composes four knobs: the `ColorScheme`, `Typography.material2021(platform: defaultTargetPlatform)`, an `IconThemeData(color: scheme.onSurface, size: 24)`, and the theme's `extensions` list, which carries `AnalysisColors`. Per-widget theme overrides (AppBar, FAB, dialogs, inputs) are deliberately not centralized here; each feature styles its own widgets.

The two schemes come from `lib/ui/core/theme/color_schemes.dart`: a single `ColorScheme.fromSeed` per brightness, both driven by `Colors.grey[800]` as seed, `Colors.pinkAccent` as `primary` and `Colors.blueAccent` as `secondary`. Any future accent change is one edit, and the shell seed is the only seed the app-level themes read.

Theme selection is reactive. `App` (`lib/app/app.dart`) watches `themeModeProvider` and passes `theme`/`darkTheme`/`themeMode` to `MaterialApp.router`. The provider chain in `lib/app/providers/theme_provider.dart` returns the `themeModeStream` value when available, falling back to `initialThemeModeProvider` (eagerly overridden by `bootstrap()` with the persisted preference so the first frame does not flash) and then `ThemeMode.light`. The persistence side and the Settings control belong to [bootstrap and routing](Bootstrap-and-Routing).

### Analysis tokens

`AnalysisColors` (`lib/ui/core/theme/analysis_colors.dart`) is an `@immutable ThemeExtension` holding the exact Analysis-screen colours, with a `light` and a `dark` constant. Both app themes register it, so `AnalysisColors.of(context)` — `Theme.of(context).extension<AnalysisColors>()!`, a force-unwrap — is safe anywhere below `MaterialApp`.

The token set is semantic, not named by widget: surfaces (`bg`, `card`, `line`, `outline`), control chrome (`track`, `thumb`, `thumbShadow`, `sel`, `off`), text ramp (`fg`, `fg2`, `fg3`, plus `onBg`/`onFg` for inverted chips), and the two chart series families (`exp`, `expText`, `expTint` and `inc`, `incText`, `incTint`). `copyWith` covers all fields and `lerp` interpolates every colour; because `BoxShadow.lerpList` pads the shorter list with zero-sized shadows, `lerp` returns the exact endpoint lists at `t == 0` and `t == 1`, so a theme switch does not leave a phantom shadow. Chart views read their colours from this extension rather than from `ColorScheme` — see [analysis charts](Analysis-Charts).

The same file carries the other two Analysis design contracts:

- `AnalysisMotion` — `standardCurve`/`standardDuration` (200 ms, `cubic-bezier(.2,.6,.2,1)`) for state colour changes, `emphasizedCurve`/`emphasizedDuration` (360 ms, `cubic-bezier(.16,1,.3,1)`) for bar heights and share-bar widths, and `searchExpandDuration` (280 ms).
- `analysisText(...)` — builds a `TextStyle` from a CSS `font-size`/`line-height` pair, converting to `height: lineHeight / size` with `TextLeadingDistribution.even` for half-leading like CSS, forcing `letterSpacing: 0` (otherwise Material's ambient spacing leaks in: `bodyMedium` 0.25, `labelLarge` 0.1), and optionally `FontFeature.tabularFigures()` for amounts. A caller that wants spacing sets it explicitly.

## The single 600dp breakpoint

There is exactly one adaptive threshold: a width of 600 or more is **wide**. The shell and the form routes read it from `LayoutBuilder` constraints; sheets read `MediaQuery.sizeOf(context).width`.

```text
flowchart TD
    form["_AdaptiveFormRoute: LayoutBuilder maxWidth"] --> q1{"width < 600"}
    q1 -->|yes| full["child renders edge-to-edge"]
    q1 -->|no| dlg["centered Dialog on a black54 scrim, max 560 wide"]
    sheet["showAdaptiveSheet: MediaQuery.sizeOf width"] --> q2{"width >= 600"}
    q2 -->|no| bottom["showModalBottomSheet at heightFactor of the screen"]
    q2 -->|yes| dialog["Dialog capped at maxWidth x maxHeight"]
```

Caption: the two sanctioned 600dp switches — form routes from `LayoutBuilder`, sheets from `MediaQuery.sizeOf`.

Only two reuse points for new work are sanctioned: `_AdaptiveFormRoute` in `lib/app/router.dart` for modal form routes, and `showAdaptiveSheet` for pickers and sheets. **Do not add a breakpoint, an in-screen layout switch or a list-to-grid conversion without changing [`PRD.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/PRD.md) first.** Home in particular stays single-pane at every width; the two-pane layout the PRD lists for Home is unbuilt and needs a PRD change before it appears.

The switch sites that exist:

| Site | Narrow (<600dp) | Wide (>=600dp) |
|---|---|---|
| `AdaptiveShell` (`lib/ui/core/widgets/adaptive_shell.dart`) | `NavigationBar` in `bottomNavigationBar` | `NavigationRail` with `labelType: all` + `VerticalDivider` + `Expanded(child)` |
| `_AdaptiveFormRoute` (`lib/app/router.dart`) | child full-screen | centered `Dialog`, `ConstrainedBox(maxWidth: 560)`, `insetPadding: 24`, on a `Colors.black54` `Scaffold` |
| `showAdaptiveSheet` (`lib/ui/core/widgets/adaptive_sheet.dart`) | `showModalBottomSheet` sized by `heightFactor` | `Dialog` capped at `maxWidth` x `maxHeight` |
| `showManageAccountsSheet` (`lib/ui/features/settings/views/manage_accounts_sheet.dart`) | non-dismissible sheet, `heightFactor: 0.75` | non-dismissible `Dialog`, 480 x 560 |
| `showAnalysisSheet` (`lib/ui/features/analysis/charts/views/analysis_sheet.dart`) | Analysis-styled sheet carrying its own card surface | `Dialog` with the same card, `maxWidth: 480` |
| `RecurringRulesScreen` (`lib/ui/features/recurring/views/recurring_rules_screen.dart`) | extended FAB | `AppBar` add `IconButton`, no FAB |

The last three are pre-existing local copies of the same threshold rather than new reuse points. `showManageAccountsSheet` keeps its own copy because both presentations are non-dismissible, which `showAdaptiveSheet` does not express; `showAnalysisSheet` needs the Analysis card colours and a 32% scrim; `RecurringRulesScreen` is the one in-screen switch, moving its create action between an extended FAB and an `AppBar` action.

### The shell

`AdaptiveShell` is a `StatelessWidget` that takes `currentIndex`, `onDestinationSelected` and the branch child, builds the three destinations (Home, Analysis, Settings) from `AppLocalizations`, and wraps everything in one `LayoutBuilder`. Above 600 it composes `Row[NavigationRail, VerticalDivider(thickness: 1, width: 1), Expanded(child)]`; below it, the child is the `Scaffold` body and a `NavigationBar` is the `bottomNavigationBar`. `lib/app/router.dart` mounts it inside `StatefulShellRoute.indexedStack`, passing `shell.currentIndex` and `shell.goBranch`.

The Settings destination icon is its own `ConsumerWidget` (`_SettingsNavIcon`) that watches only `availableAppUpdateProvider.select((update) => update != null)`, so an update appearing rebuilds the icon and nothing else. When the update exists it shows a label-less `Badge` (a dot) and, because a dot is not readable, a `Semantics` label carrying the localization string.

### Form routes

`_AdaptiveFormRoute` is documented in source as the single source of truth for the form-route breakpoint constants. Below 600 it returns the child untouched, so the route's fullscreen-dialog page transition gives a normal full-screen form. At 600 and above it returns a `Scaffold` with `Colors.black54` background, a `SafeArea`, a `Center`, a `ConstrainedBox(maxWidth: 560)` and a `Dialog(insetPadding: EdgeInsets.all(24), clipBehavior: Clip.antiAlias)` holding `SizedBox.expand(child: child)`.

It wraps `/settings/recurring/new`, `/settings/recurring/:id`, `/settings/import`, `/settings/export` and `/settings/backup`, and — through `_AdaptiveTransactionFormRoute` — `/home/add`, `/home/edit/:id`, `/home/shopping-list/new` and `/home/shopping-list/:itemId`. The account form routes (`/settings/manage-accounts/new`, `/settings/manage-accounts/:id`) deliberately bypass it and stay full-screen at every width. All of these are pushed on the root navigator via `_modalPage`, which picks a `CupertinoPage` with `fullscreenDialog: true` on iOS/macOS and a `MaterialPage` elsewhere.

### Sheets

`showAdaptiveSheet<T>` is generic over the value the picker returns and takes `heightFactor`, plus optional `maxWidth` (default 480) and `maxHeight` (default 560). Above 600 it calls `showDialog` with a `Dialog(clipBehavior: Clip.antiAlias)` wrapping a `ConstrainedBox`; below, `showModalBottomSheet` with `isScrollControlled: true`, `useSafeArea: true` and a `FractionallySizedBox(heightFactor: ...)`. The widths are capped so a picker opened from a form that is itself a dialog does not stack an unbounded phone sheet inside it.

Current callers and their sizing: the category picker (`showCategoryPicker`, 0.9 high, 560 x 600) and the account picker (0.6) and the CSV account-resolution sheet (0.75), the last two on the 480 x 560 defaults. The category picker body is the same `CustomScrollView` → per-type title `SliverToBoxAdapter` + `SliverGrid` (five per row) in both containers.

## Shared widget helpers

Three helpers keep one-off presentation out of the feature slices, and they are the only widgets in `lib/ui/core/widgets/` besides the shell:

- **`showConfirmDialog`** (`confirm_dialog.dart`) — an `AlertDialog` with a `commonCancel` `TextButton` and a confirm action. It resolves to `true` only for the confirm action; Cancel and a barrier dismiss both resolve through `?? false`, so callers can `if (!await showConfirmDialog(...)) return;` without a nullable check. `tonal: true` renders the confirm as `FilledButton.tonal`, used by the delete and restore confirmations.
- **`showUndoSnackBar`** (`undo_snack_bar.dart`) — an extension on `ScaffoldMessengerState`. It calls `clearSnackBars()` first so an older Undo cannot outlive the change it belongs to, then shows a `SnackBar` with `duration: kUndoWindow` (4 s, from `lib/core/constants.dart`) and an Undo `SnackBarAction`. `persist: false` is required: a `SnackBar` with an action otherwise ignores its `duration` and stays after the change has committed. It returns the `ScaffoldFeatureController`, which lets a caller close the snackbar itself — `PendingSnackBars` does exactly that when the skip window ends.
- **`RedirectToCenter`** (`redirect_to_center.dart`) — a `SingleChildRenderObjectWidget` whose render object re-dispatches a hit test that lands inside its box but misses every child target to the box's centre, as Material buttons do with their padded tap target. The calculator keypad wraps each key cell in it so a press on the margin or a clipped corner still reaches the key.

### Where the pending snackbars live

`PendingSnackBars` (`lib/ui/features/home/views/pending_snack_bars.dart`) is the reference for effect-driven feedback that must outlive its screen. It is mounted once in `router.dart`, above `AdaptiveShell`, and is the only widget that binds `PendingController`'s effect listener. Approve and skip failures and the skip Undo therefore still show after `PendingSection` unmounts or the user moves to another tab; the section itself owns no effect wiring. The Undo follows the controller's skip window (`skippingId`) rather than its own timer, closing when the window ends so a late failure can queue behind it instead of clearing it.

## Text scale contract

Every scrollable region must survive a **2x** system text scale. Two escape hatches are allowed, and only these:

- **Fixed-height widgets clamp at 1.5x** via `MediaQuery.textScalerOf(context).clamp(maxScaleFactor: 1.5)`: the calculator keypad's key labels (`calculator_keypad.dart`), the splash day counter (`splash_day_count.dart`), and the Analysis app-bar title in its fixed 64dp toolbar (`analysis_screen.dart`). The Analysis screen reads the scaler from its own context on purpose — `AppBar`'s M3 title clamp is 1.34x — and copies it into a `MediaQuery` around the title row.
- **Widgets that can reflow, reflow.** The Home summary strip stacks each label/amount pair when `MediaQuery.textScalerOf(context).scale(1) >= 1.5` so every amount gets the full card width. The Home FAB row is wrapped in `TextScaler.noScaling`: FABs are icon-primary touch targets and their label does not track the system scale, so the pair never overflows.

`FittedBox` is not an escape hatch, because it hides overflow by shrinking text instead of scaling it; a test asserts the rendered size rather than the absence of an exception.

Charts measure rather than assume. `charts_summary_card.dart` and `daily_bar_chart.dart` lay out `TextPainter`s with `MediaQuery.textScalerOf(context)` (and `daily_bar_chart.dart` also with `MediaQuery.boldTextOf` and the locale) to reserve label and chip space, and the bar-label placement is memoised on the resolved labels, rod width, style, bold-text flag and text scaler, so a scale change recomputes once.

### Lazy builders and extents

User-data lists render lazily, per the performance rules: `ListView.builder` / `SliverList.builder`, or a capped page behind an expander. `PendingSection` collapses past 5 visible tiles behind a "Show N more" toggle (`_kPendingCollapseThreshold`) and `SelectedSliceItemsList` pages its drill-down rows 50 at a time (`_kDrilldownPageSize`). Never map unbounded rows into a `Column` inside a `SingleChildScrollView`; Home's single-day `Column` is the one exception because its row count is bounded.

Alongside that:

- **No `itemExtent` on rows that contain text.** A fixed row extent clips at 2x scale.
- **No fixed grid `mainAxisExtent`.** Derive the text's share from the scaler: the category picker's tile grid uses `mainAxisExtent: 70 + MediaQuery.textScalerOf(context).scale(18)` so padding, icon and gap take the constant 70 and the label row grows with the scale.
- **A `RepaintBoundary` on each animated chart, because fl_chart adds none**: `CategoryPieChart` gets one in `charts_section.dart` (`_pieKey`) and `DailyBarChart` gets one in `charts_trend_card.dart`. Don't add more without a DevTools repaint trace.

## Verifying a change

The breakpoint and text-scale contracts are covered by widget tests on both sides of 600:

- `test/widget/app/adaptive_shell_test.dart` pins `AdaptiveShell` to a `NavigationBar` at 400dp and a `NavigationRail` at 900dp, inside a `SizedBox` so `LayoutBuilder` sees a predictable width.
- `test/widget/app/adaptive_sheet_test.dart` hosts `showAdaptiveSheet` in a `MediaQuery(data: MediaQueryData(size: ...))` wrapper and asserts a `BottomSheet` at 390 wide and a `Dialog` at 1000 wide, checking the propagated `maxWidth`/`maxHeight` constraints.
- `test/unit/app/router_test.dart` drives the real router with `tester.binding.setSurfaceSize` and asserts `/home/add` renders inside a `Dialog` at 1000 x 800 and stays full-screen at 390 x 844.
- 2x text scale cases use `MaterialApp.builder: textScaleBuilder(2)` from `test/support/text_scale.dart`; the whole-page Analysis check (`test/widget/features/analysis/analysis_page_text_scale_test.dart`) loads Roboto so widths are realistic.
- The theme wiring has its own reactivity test (`test/widget/app/theme_reactivity_test.dart`), and the shared helpers have `confirm_dialog_test.dart` and `undo_snack_bar_test.dart`.

Where a screen's layout primitives are specified (Home's slivers, the bottom-pinned keypad, the picker grid), the canonical examples are the live feature screens listed in [`docs/architecture/ui-and-layout.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/ui-and-layout.md); the transaction form is covered in [transaction entry](Transaction-Entry).


<details>
<summary>Sources (41 files at <code>a32e7f4</code>)</summary>

- [`AGENTS.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/AGENTS.md)
- [`docs/architecture/layers.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/layers.md)
- [`docs/architecture/ui-and-layout.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/docs/architecture/ui-and-layout.md)
- [`import_analysis_options.yaml`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/import_analysis_options.yaml)
- [`lib/app/app.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/app.dart)
- [`lib/app/providers/theme_provider.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/providers/theme_provider.dart)
- [`lib/app/router.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/app/router.dart)
- [`lib/core/constants.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/core/constants.dart)
- [`lib/ui/core/theme/analysis_colors.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/theme/analysis_colors.dart)
- [`lib/ui/core/theme/app_theme.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/theme/app_theme.dart)
- [`lib/ui/core/theme/color_schemes.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/theme/color_schemes.dart)
- [`lib/ui/core/widgets/adaptive_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/widgets/adaptive_sheet.dart)
- [`lib/ui/core/widgets/adaptive_shell.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/widgets/adaptive_shell.dart)
- [`lib/ui/core/widgets/confirm_dialog.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/widgets/confirm_dialog.dart)
- [`lib/ui/core/widgets/redirect_to_center.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/widgets/redirect_to_center.dart)
- [`lib/ui/core/widgets/undo_snack_bar.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/core/widgets/undo_snack_bar.dart)
- [`lib/ui/features/analysis/charts/views/analysis_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/analysis_sheet.dart)
- [`lib/ui/features/analysis/charts/views/charts_section.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/charts_section.dart)
- [`lib/ui/features/analysis/charts/views/charts_summary_card.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/charts_summary_card.dart)
- [`lib/ui/features/analysis/charts/views/charts_trend_card.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/charts_trend_card.dart)
- [`lib/ui/features/analysis/charts/views/daily_bar_chart.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/daily_bar_chart.dart)
- [`lib/ui/features/analysis/charts/views/selected_slice_items_list.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/charts/views/selected_slice_items_list.dart)
- [`lib/ui/features/analysis/views/analysis_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/analysis/views/analysis_screen.dart)
- [`lib/ui/features/categories/views/categories_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/views/categories_screen.dart)
- [`lib/ui/features/categories/views/category_display.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/views/category_display.dart)
- [`lib/ui/features/categories/views/category_picker.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/categories/views/category_picker.dart)
- [`lib/ui/features/home/views/home_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/home_screen.dart)
- [`lib/ui/features/home/views/pending_section.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/pending_section.dart)
- [`lib/ui/features/home/views/pending_snack_bars.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/pending_snack_bars.dart)
- [`lib/ui/features/home/views/summary_strip.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/home/views/summary_strip.dart)
- [`lib/ui/features/recurring/views/recurring_rules_screen.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/recurring/views/recurring_rules_screen.dart)
- [`lib/ui/features/settings/csv_import/views/csv_account_resolution_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/csv_import/views/csv_account_resolution_sheet.dart)
- [`lib/ui/features/settings/views/manage_accounts_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/settings/views/manage_accounts_sheet.dart)
- [`lib/ui/features/splash/views/splash_day_count.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/splash/views/splash_day_count.dart)
- [`lib/ui/features/transactions/views/account_picker_sheet.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/account_picker_sheet.dart)
- [`lib/ui/features/transactions/views/calculator_keypad.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/lib/ui/features/transactions/views/calculator_keypad.dart)
- [`PRD.md`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/PRD.md)
- [`test/support/text_scale.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/support/text_scale.dart)
- [`test/unit/app/router_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/unit/app/router_test.dart)
- [`test/widget/app/adaptive_sheet_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/app/adaptive_sheet_test.dart)
- [`test/widget/app/adaptive_shell_test.dart`](https://github.com/BigtoC/ledgerly/blob/a32e7f4376150b5a9668d1866fba6e28afdd78b8/test/widget/app/adaptive_shell_test.dart)

</details>

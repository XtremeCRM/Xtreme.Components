# Changelog

All notable changes to Xtreme.Components are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and the packages use
[Semantic Versioning](https://semver.org/). Every package in a release carries the same
version. The publish workflow refuses a tag whose version has no section below.

## [Unreleased]

### Changed

- Build against Uno.Sdk 7.0.22 (Uno.WinUI 7.0.65); was 7.0.5.
- TableView: Shift + mouse wheel scrolls sideways by 15% of the visible width per notch; was a fixed 30 px
  (XtremeCRM XU-1628).

### Fixed

- TableView: Shift + mouse wheel also works when Shift was pressed while another window or a hosted web view
  had the keyboard, and Shift no longer reverses a sideways wheel (XtremeCRM XU-1628).

## [0.1.0-preview.14] - 2026-11-30

### Added
- Scheduler: `SchedulerControl.ToolbarTrailingContent` (`UIElement?`) shows the host's own element at the
  far right of the toolbar, after Settings (XtremeCRM XU-1402, the "open in its own window" button). It is
  pinned there in a column of its own: it never moves into the overflow menu, and its width counts when
  the bar decides what does. `SchedulerToolbar.SetTrailingContent` does the same for standalone use.

### Changed
- Scheduler: on a toolbar too narrow even for its always-on items, the Visible tiles button, the
  Settings gear and the Adornments dropdown now fold into the More menu instead of being clipped off the
  right edge. Each becomes an entry that opens the button's own menu or panel from the More button. They
  are the last to go, in that order, after the custom buttons, Today and the view switcher. Only the date
  navigation, More and the host's trailing content stay on the bar at any width.

## [0.1.0-preview.13] - 2026-11-29

### Fixed
- Primitives: `ChipPickerControl` caps each chip by the width its parent offers (the measure constraint),
  not by the dropdown button's current `ActualWidth` (XtremeCRM XU-538). A content-sized picker (an Auto
  column, a horizontal StackPanel) is only as wide as the chips already allowed, so the old cap could only
  shrink: a chip that arrived while the button showed just its title stayed clipped at ~35px. With an
  infinite constraint there is no layout cap; `CalculatedMaxChipWidth` still applies.

## [0.1.0-preview.12] - 2026-11-27

### Added
- Scheduler: `SchedulerControl.ScrollToTime(DateTime time, object? resourceId = null)` brings a time
  into view, for a host list beside the scheduler (XtremeCRM XU-1366, the optimizer's ranked slots).
  Day and Week scroll the time to near the top of the viewport and centre the resource's column when
  it is shown; a day that isn't on screen is navigated to first. Month, Agenda and Planner navigate
  to the day only.
- Scheduler: per-resource working hours (XtremeCRM XU-1370). `SchedulerControl.ResourceWorkDays` takes
  one `ResourceWorkDay` per resource per day (start, end, day off, override). Day and Week shade each
  resource's column outside its own hours (all of it on a day off) and draw a thin line at the start and
  end; an override gets a small dot in the middle of each line (mid-column on a day off). Month lists the
  resources that are off under each day number and shades a day when all of them are off. Resources and
  days with no row keep the global `WorkDayStart`/`WorkDayEnd` band. New theme token `WorkHoursLine`.
- Scheduler: `SchedulerControl.ResourceHeaderContextRequested` is raised on a right-click on a resource's
  column header in Day and Week, with the resource, the day (null for a header spanning several days)
  and the click position, so the host can offer its own menu. With one day showing (Day view grouped by
  resource), the resource's name header carries that day too.

## [0.1.0-preview.11] - 2026-11-25

### Fixed
- Scheduler: the date picker and the toolbar menus open when the host has moved the scheduler into
  another window (for example a popped-out Scheduler). A flyout keeps the window it first opened in,
  so after the move `ShowAt` threw "XamlRoot is ambiguous" and nothing opened (XtremeCRM XU-1360).
  The toolbar now points its flyouts (its own and those of host-supplied buttons) at its current
  window whenever it loads into one, and again before the date picker opens.

### Changed
- Scheduler: one mouse or pen click on a day in the date picker loads that day and closes the picker,
  with no Apply (XtremeCRM XU-1360). Ctrl-click, Shift-click and touch taps still build a set of several
  days (the first one starts a new set rather than adding to the dates on screen), and Range mode still
  takes two taps; Clear and Apply show only while several days are being picked.

### Added
- Primitives: `MultiMonthDateNavigator.PlainClickCommits`, `DayCommitted`, `IsPickingSeveral` and
  `IsPickingSeveralChanged`, for hosts that apply a single day on a plain click.

## [0.1.0-preview.10] - 2026-11-17

### Fixed
- Scheduler: re-supplying `ToolbarAdornments` no longer rebuilds the adornment group once per change
  notification. A host that refreshes the group as `Clear()` plus one `Add` per template (for example
  to enable the buttons only while an appointment is selected) caused N+1 full rebuilds of every
  button, menu item and icon. With a few dozen image templates that was hundreds of milliseconds of
  UI-thread work per selection change, enough to push a double-click outside its 400 ms window so
  the appointment never opened (XtremeCRM XU-1264). Changes are now pushed to the toolbar once per
  dispatcher tick, and when the new entries match the current ones except for `IsEnabled` the
  existing controls are updated in place (no rebuild, no icon decode). A toolbar or menu click now
  raises the entry as last supplied.

## [0.1.0-preview.9] - 2026-11-13

### Changed
- **Breaking:** every package is now built with Uno.Sdk 7.0.5 (Uno.WinUI 7.0) and targets `net11.0`.
  Uno 7 cannot load libraries built for Uno 6.x, and these packages cannot be loaded by an Uno 6.x
  app, so a consuming app has to move to Uno.Sdk 7 and a `net11.0-*` head at the same time.
- **Breaking:** `Xtreme.Components.TableView` depends on the new `Xtreme.WinUI.TableView` package
  instead of `WinUI.TableView`. Upstream WinUI.TableView (through 1.5.1) is built against Uno.WinUI
  6.5 and does not load on Uno 7, so this repository now builds it: `Xtreme.WinUI.TableView`
  `1.5.1-uno7.1` is WinUI.TableView 1.5.1 compiled for Uno 7, with the same `WinUI.TableView`
  assembly and namespace. An app that referenced `WinUI.TableView` directly must switch that
  reference to `Xtreme.WinUI.TableView` (both ship `WinUI.TableView.dll`). The source changes
  replace two Uno-only APIs that Uno 7 removed and work around one Uno 7 crash (see below). The
  full list is in `src/Xtreme.WinUI.TableView/UPSTREAM.md`.

### Added
- `Xtreme.WinUI.TableView` `1.5.1-uno7.1`. It is versioned on its own (upstream version plus
  `-uno7.N`) rather than with the other packages; a release re-pushes it with skip-duplicate.
- `Xtreme.Components.Primitives`: the chip picker's `FlowLayout` uses `MinItemSpacing`. Uno 7
  aligned `FlowLayout` with WinUI and renamed `MinColumnSpacing` / `MinRowSpacing` to
  `MinItemSpacing` / `LineSpacing`; apps that use `FlowLayout` in their own XAML need the same rename.

### Fixed
- Worked around an Uno 7.0.32 crash: a `RenderTargetBitmap.RenderAsync` of a zero-pixel element
  ends the process from the finalizer thread. To avoid it, `DockHost` skips the unpin slide-out
  snapshot, and `Xtreme.WinUI.TableView`'s column header skips its reorder drag visual, when the
  element is under one physical pixel.

## [0.1.0-preview.8] - 2026-11-11

### Added
- `Xtreme.Components.Docking`: a host can now choose how floating windows are constructed.
  `Win32DockPlatformServices.WindowFactory` builds the pool's spare windows and the fallback window
  used when the pool is empty, and `IDockPlatformServices.CreateFloatWindow()` (default
  `new Window()`) is what `DockHost` calls when the platform has no window ready. Use it to give
  floats a different render backend from the main window. For example, building them with the
  software renderer avoids the Uno 6.7 Win32 crash where a closing window's render thread is still
  inside an OpenGL frame (unoplatform/uno#25373).

## [0.1.0-preview.7] - 2026-11-10

### Fixed
- `Xtreme.Components.Scheduler`: the scheduler no longer goes blank for a moment when it is
  reparented. A `DockHost` rebuild (a pane opening, closing, pinning or resizing) detaches the
  document and re-adds it, which raises `Loaded` again; the control used to rebuild its whole grid on
  every `Loaded`. It now renders on the first `Loaded` only, and on a later one only if the theme
  changed while it was detached. The grid is already current because every property change
  re-renders straight away.
- `Xtreme.Components.Docking`: `DockHost` no longer shows an empty frame when a pane closes, pins
  or unpins. A rebuild re-adds every pane and the document into new wrappers, and on Uno Skia a
  frame could paint before they were laid out, leaving the whole host blank for about 100 ms. The
  rebuild now runs a layout pass before returning.

## [0.1.0-preview.6] - 2026-11-10

### Fixed
- `Xtreme.Components.Scheduler`: a long list of adornment toggles no longer crowds the toolbar. When
  the bar doesn't fit, the adornment button row folds into its "Adornments" dropdown first, before
  any other command moves into the overflow menu, so the view switcher, date navigation and host
  buttons (such as a Map toggle) stay on the bar at any window width. Before, the row folded only
  below the 720px narrow threshold, so a wide window with many adornments pushed the view switcher
  into the overflow menu or off the edge.
- `Xtreme.Components.Scheduler`: the toolbar re-runs its fit when the Tiles button appears or
  disappears, so a late-arriving Tiles button can't leave the bar overflowing.

## [0.1.0-preview.5] - 2026-11-10

### Added
- `Xtreme.Components.Primitives`: `TypeableDatePicker`, a `CompactCalendarDatePicker` you can type
  a date into (`10/15/2026`, `10/15/26`, `101526`, `t` for today) with the calendar button kept. It
  is a `CalendarDatePicker`, so swapping one in is a tag rename. Invalid text is kept on screen with
  a red border and a message instead of being dropped; `HasInvalidEntry` reports it.

## [0.1.0-preview.4] - 2026-10-15

### Added
- `Xtreme.Components.Cards`: `SectionCard.HeaderFit`. Set it to `SectionCardHeaderFit.Abbreviate`
  and the tab headers shorten as the card narrows, down to icon only, before any tab moves into
  the overflow menu. The fit is measured (each header at the strip's real font against the strip's
  real width), not a breakpoint table, and a shortened tab shows its full header as a tooltip. The
  default, `Overflow`, keeps today's behavior.
- `Xtreme.Components.Cards`: `LabelAbbreviation`, the shortening rule behind it (first N letters
  plus ".."; zero letters means icon only), public so hosts can shorten their own labels the same way.
- Gallery: the Cards page has a header-fitting demo, a width slider over an `Abbreviate` card and
  an `Overflow` card.

### Changed
- `Xtreme.Components.Cards`: `SectionCard`'s tab strip no longer reserves NavigationView's empty
  48px `PaneCustomContent` column, so more tabs fit before the overflow menu appears.

## [0.1.0-preview.3] - 2026-10-14

### Added
- `Xtreme.Components.Primitives`: `MultiMonthDateNavigator.OneMonthHeight`, the height the
  navigator needs to show one whole month, for hosts that size it.

### Fixed
- `Xtreme.Components.Scheduler`: the toolbar's date-range picker opens fully inside the window. A
  remembered size bigger than the window (saved on a larger screen, or by another instance sharing
  the settings) is shrunk to fit for that opening, without overwriting the remembered size; before,
  the panel opened with its top, and the months, off screen.
- `Xtreme.Components.Scheduler`: resizing the date-range picker grows and shrinks it from a fixed
  top-left corner; the panel no longer jumps around while the grip is dragged. The grip stops at
  the window edge, and the panel always stays tall enough to show one whole month.

## [0.1.0-preview.2] - 2026-10-14

### Changed
- `Xtreme.Components.Docking`: the docking guides are redrawn. Each button is a small window
  picture with the landing part filled in, the buttons of a compass share one raised cross-shaped
  plate, the document compass shows the document at its center, and the inner and outer buttons
  picture the difference between the two bands. Colors come from the new optional
  `XcDockGuide<Role>Brush` tokens; the landing wash is a lighter tint that stays visible over a
  blue pane.
- `Xtreme.Components.Docking`: floating windows are placed. A first float opens over the pane at
  its docked size (capped at 80% of the monitor), a drag float opens under the pointer with the
  grab point kept, a pane that floated before reopens at its last size (and, from the menu, its
  last position), and every new window is fitted onto a connected monitor. A docked pane's last
  floating bounds are saved in the layout. On Windows the screen mapping uses the real client area
  instead of an estimated title bar.

### Fixed
- `Xtreme.Components.Docking`: a canceled pointer or a lost pointer capture no longer commits the
  drag (it could float or move the pane); it cancels. Escape cancels an in-host drag.
- `Xtreme.Components.Docking`: a drop whose placement throws, a window that fails to construct, the
  host unloading mid-drag, or a floating pane closing during its drag-back no longer leaves guides
  on screen, a pane stranded with no window, or a drag armed that blocks every later drag.
- `Win32DockPlatformServices`: a throwing drag callback no longer silences the tracker, a dead
  window stops its tracker, and a disposed tracker forgets an in-progress carry so a pooled window
  can't inherit it.

## [0.1.0-preview.1] - 2026-10-14

First release from the public repository. The code was extracted from
[XtremeCRM.Uno](https://github.com/XtremeCRM/XtremeCRM.Uno) `ClientApps/Xtreme.Components`
(itself the former standalone `Uno.Scheduler` 0.1.0 package) and split into one package per
family on a shared version.

### Added
- `Xtreme.Components.Core`: `ComponentTheme`, the `ActualTheme`-driven surface and outline
  brushes shared by Docking and Cards, with high-contrast overrides read from the
  `XcHighContrast` sentinel key.
- `Xtreme.Components.Primitives`: `MaskedTextBox` + `InputMask`, `TypeableTimeBox`,
  `CompactCalendarDatePicker`, `MonthYearPicker`, `MultiMonthDateNavigator` (moved out of the
  Scheduler, which now depends on Primitives), `PagingControl`, `ColumnFlowPanel`, `WrapPanel`,
  `ExpanderClipFix`, `ToastControl`, `EditorActionBar`, `CopyButton`, `DateTimePicker`
  (was `XtremeDateTimePicker`), `CriteriaPanel`, `ChipPickerControl` + `ChipPickerDialog`
  (items are `ChipItem`, was `ChipVM`), `OverlayGlyphIcon`. Font sizes and field styles read
  the `XcFontSizeBody` / `XcFontSizeCaption` / `XcFontSizeTitle` / `XcFieldLabelStyle` /
  `XcListViewItemStyle` / `XcListSectionHeaderTextStyle` resources.
- `Xtreme.Components.Core`: `ComponentHost` with the optional `CurrentTheme` and
  `ResolveGeometry` hooks, `TryGetBrush` and `PrepareDialog`.
- `Xtreme.Components.TableView`: `RowFlagDecorator` + `RowFlag` for `WinUI.TableView` rows,
  with a `BrushResolver` seam (default: the row's `ActualTheme` through `ComponentHost`).
- Theming: Core ships `Themes/Generic.xaml` with the `Xc*` font and style tokens; the Scheduler
  and calendar palettes resolve `XcScheduler<Role>Brush` / `XcCalendar<Role>Brush` tokens before
  their built-in values; `ComponentHost.NotifyResourcesChanged()` drops the cached lookups.
  See `docs/theming.md`.
- `samples/Xtreme.Components.Gallery`: desktop + WebAssembly gallery with one page per family,
  published to GitHub Pages from `main`; `--selftest` on desktop opens every page.
- `Xtreme.Components.Docking`: `Win32DockPlatformServices`, the Windows implementation of
  `IDockPlatformServices` (window pool, owned float windows, drag tracking, drag translucency),
  ported from the XtremeCRM app. `HostWindow` is a property, diagnostics go to an optional `Log`
  hook, and the floating window's HWND comes from Uno's `WindowHelper.GetNativeWindow` with the
  foreground-window heuristic as fallback.
- Public API baseline: every package carries `PublicAPI.Shipped.txt` / `PublicAPI.Unshipped.txt`
  under `Microsoft.CodeAnalysis.PublicApiAnalyzers`, so an API change is a visible diff.
- `Xtreme.Components.Scheduler`: `SchedulerControl` with Day, Week, Month, Agenda and
  multi-resource Planner views; drag-to-move, resize and click-to-create reported as events;
  external drag-drop via `ISchedulerDroppable`; per-resource IANA time zones; recurring-event
  indicators; templatable appointments.
- `Xtreme.Components.Docking`: `DockHost`, `DockItem`, `DockSplitter`;
  tab groups and side-by-side layers; auto-hide rails with slide-in flyouts; float to an OS
  window and drag back to re-dock through `IDockPlatformServices`; layout document v5 through
  `IDockPersistence`.
- `Xtreme.Components.Cards`: `CardDockerControl` (drag cards into panels across a column grid)
  and `SectionCard` / `SectionCardTab` (card frame with a top-pane tab strip).
- `Xtreme.Components`: meta-package depending on every family.

### Changed
- `Xtreme.Components.CardDocking` namespace renamed to `Xtreme.Components.Cards` to match the
  package id.
- `SectionCard` moved from `Xtreme.Shell.Controls` into `Xtreme.Components.Cards`.
- High-contrast surface keys renamed from `XtremeDockSurfaceBrush` /
  `XtremeDockSurfaceOutlineBrush` (sentinel `XtremeHcCardColor`) to `XcSurfaceBrush` /
  `XcSurfaceOutlineBrush` (sentinel `XcHighContrast`).

### Since extraction: guides and API completeness

Every package has a full guide under `docs/`. Writing them surfaced API gaps, closed before
this first release (XU-898..902). Changes below are relative to the extracted code.

#### Added
- Scheduler: `AppointmentModel.Clone()`, `EmptySlotSelectedArgs.IsAllDay`. The Planner gains
  click and Ctrl multi-select, double-click edit and create, `EmptySlotSelected`, hover cards,
  context menus (also read-only), `HideIdleResources` and `GroupMode.ByDay` interaction. Month
  and Agenda raise select, edit and context events; Month double-click creates an all-day item.
  Tiles honor `Position`, `Alignment`, offsets, `Glyph`, colors and `Tooltip`; the adornment
  toolbar group honors `IsToggle`, `IsChecked`, `Command` and `MenuItems`.
- Docking: `DockItemCloseRequestedEventArgs` (cancelable, also raised by a floating window's
  close button), `DockHost.PersistenceProperty` and `EdgePriorityProperty`. Layout document v6
  persists floating state and bounds, the selected tab per group and in-layer column ratios
  (v1 to v5 still read). Panes hidden by `DockNarrowBehavior.Hide` are listed in the restore menu.
- Primitives: `InputMask` letter (`A`), alphanumeric (`*`) and escape (`\`) slots plus
  `ExtractSlots`; `MaskedTextBox.CharacterCasing`; `PagingControl.CurrentPageChanged`,
  `PageSizeChanged`, `LayoutMode`, `ShownLayout` and `PagingLayoutMode`;
  `MonthYearPicker.SelectedDateChanged`; `CriteriaPanel.FieldValueChanged`;
  `MultiMonthDateNavigator.FirstDayOfWeek` and keyboard navigation; `XcExcludedBrush`,
  `XcChipBackgroundBrush` and `XcChipForegroundBrush`.
- Cards: `SectionCard.SelectedIndex`, `SelectedTab`, `SelectionChanged`; `SectionCardTab.Icon`;
  `CardDockerPanel.PreferredColumn`; `CardDockerControl` text and brush properties; panel drag
  and keyboard moves (Ctrl+arrows, Delete).
- Core: `ComponentHost.PrepareDialog(ContentDialog, XamlRoot?)`.
- TableView: `RowFlagOptions`, `RowFlagDecorator.Detach` and `IsAttached`.

#### Changed
- Scheduler: the Planner's zoned lanes report the host's original appointment; a single click
  on an empty Planner lane selects instead of creating. `TimeIncrement` defaults per control.
  The time contract is documented: wall-clock, except Planner lanes with a `TimeZoneId` (UTC).
- Docking: every `IsOpen` change persists; `DockItem.CloseRequested` carries
  `DockItemCloseRequestedEventArgs`; floating windows are Windows-only; `DockSplitter` follows
  live theme changes; diagnostics go through the `Log` hook.
- Primitives: `TypeableTimeBox` parses `930`, `4` and `4p` (the bare-hour format threw
  before); `ChipPicker.SaveAsync` always receives the whole list; `DateTimePicker.Header` is
  `object` and `ValueChanged` fires on code changes; `MonthYearPicker` values are always the
  1st of the month; inert members (`FrontSizeRatio`, `ChipMaxWidth`, `ShowTitle`, `CanRemove`,
  `DefaultPageSize`) now work.
- Cards: `SectionCard` follows later changes to tabs, title and headers; the
  `CardDockerControl.Layout` getter returns a copy; `LayoutChanged` no longer fires for no-op
  drops; lowering then raising `ColumnCount` restores panels.
- Core: `TryGetBrush` searches merged theme dictionaries for the requested theme and only
  swallows lookup failures; surface brushes are cached per theme.
- TableView: the row flag frame is an overlay, so rows keep their own border and height.
- US English spelling throughout the docs and comments.

#### Removed
- Scheduler: public `TimeGridView`, `PlannerView`, `MonthView`, `AgendaView`, `DayColumnPanel`,
  `TimelineLanePanel`, `AllDayBanner` and `ResizeGrip` (now internal; `SchedulerControl` is the
  entry point) and the unimplemented default-editor fallback.
- Primitives: public `ChipPickerControl.WorkingItems`.

[Unreleased]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.14...HEAD
[0.1.0-preview.14]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.13...v0.1.0-preview.14
[0.1.0-preview.13]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.12...v0.1.0-preview.13
[0.1.0-preview.12]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.11...v0.1.0-preview.12
[0.1.0-preview.11]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.10...v0.1.0-preview.11
[0.1.0-preview.10]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.9...v0.1.0-preview.10
[0.1.0-preview.9]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.8...v0.1.0-preview.9
[0.1.0-preview.8]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.7...v0.1.0-preview.8
[0.1.0-preview.7]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.6...v0.1.0-preview.7
[0.1.0-preview.6]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.5...v0.1.0-preview.6
[0.1.0-preview.5]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.4...v0.1.0-preview.5
[0.1.0-preview.4]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.3...v0.1.0-preview.4
[0.1.0-preview.3]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.2...v0.1.0-preview.3
[0.1.0-preview.2]: https://github.com/XtremeCRM/Xtreme.Components/compare/v0.1.0-preview.1...v0.1.0-preview.2
[0.1.0-preview.1]: https://github.com/XtremeCRM/Xtreme.Components/releases/tag/v0.1.0-preview.1

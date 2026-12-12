# Navigation

## Purpose

Document verified OwnTV.Windows shell navigation, routes, callers, profile /
feature visibility, player interactions, More / Settings / LocalSync / Downloads
routing, source-page navigation, keyboard, mouse Back, state, persistence,
errors, cancellation, tests, upstream comparison, and limitations at commit
`fc2ee555315cee4fcf1d9e14cf7c7a4c8d8f54e6`, version `0.3.3`.

## Overview

Single-window WPF shell `MainWindow`, no multi-window router. `ShellViewbox`,
panels. `MainWindow.Navigate(ShellView)`. `MainWindow.OnNavigate*`. `App`
creates one `MainWindow`. `PlayerView` overlays. No ASP.NET / WPF Frame
navigation, `NavigationService`, `Page`, `NavigationWindow`, or external router
verified. No claim browser-style history. `MainWindow._view`,
`MainWindow._returnView`, `MainWindow._navigatingFromPlayer`.
See [Windows Architecture](Windows-Architecture).

## `ShellView`

| Value | Panel | Trigger verified |
|---|---|---|
| `Home` | `HomePanel` | `OnNavigateHome`; `Navigate(ShellView.Home)` on `OnLoaded`, startup; fallback; player return. |
| `Live` | `LivePanel` | `OnNavigateLive`; chooses `Guide` when `live_opens_in == "guide"`, else `Live`. Live channel events `OnLiveChannelRequested`, `OpenChannelAsync`. |
| `Sports` | `SportsPanel` | `OnNavigateSports`; `OnSportsSettingsRequested`; disabled → `Home` unless `RolloutFeature.F7`. `Sports.RefreshAsync`. |
| `Search` | `CatalogPanel` | `OnNavigateSearch`; `SearchBox.Focus`. Source kind `Search`. `_searchTimer`, `OnSearchTimerTick`, `OnSearchChanged`. |
| `Guide` | `GuidePanel` | `OnNavigateGuide`; `OnNavigateLive` when `live_opens_in=guide`; `_guideView.RefreshAsync`. |
| `Movies` | `MoviesPanel` | `OnNavigateMovies`; `OnNavigateDownloads` calls `Navigate(ShellView.Movies)`, `MoviesView.ShowDownloads`, `SetActive(NavDownloads, true)`. `MoviesView.RefreshAsync`. |
| `Series` | `SeriesPanel` | `OnNavigateSeries`; `_seriesView.RefreshAsync`. |
| `Settings` | `SettingsPanel` | `OnMoreSettingsRequested`, `OpenSettingsAsync`, `OnSportsSettingsRequested`; `EnsureSettingsView`; `RefreshAsync`. |
| `More` | `MorePanel` | `OnNavigateMore`; `_moreView.RefreshAsync`. |
| `LocalSync` | `LocalSyncPanel` | `OnMoreLocalSyncRequested`; `_localSyncView.RefreshAsync`; leaving stops `StopHosting`. |
| `MoreLeaf` | `MoreLeafPanel` | `OpenMoreLeaf(MoreLeafKind)`, `OnMore*`. |

### `MoreLeafKind`

`Favorites`, `History`, `Downloads`, `Backup`, `ErrorLog`, `About`, `Profiles`.
`OnMoreFavoritesRequested`; `OnMoreHistoryRequested`; `OnMoreDownloadsRequested`;
`OnMoreBackupRequested`; `OnMoreLogRequested`; `OnMoreAboutRequested`;
`OnMoreProfilesRequested`. `MoreLeafView`. `BackRequested`, `TitleRequested`,
`ChannelRequested`, `BackupImportRequested`. `OnMoreLeafBackRequested`,
`OnMoreLeafTitleRequested`, `OnMoreLeafChannelRequested`, `OnMoreBackupImportRequested`.
`LocalSync` isn't `MoreLeafKind`; Settings isn't
`MoreLeafKind`. Downloads has both `MoreLeafKind.Downloads` leaf and
`MoviesView.ShowDownloads`; verified More handler for `OnNavigateDownloads`
uses `MoviesView.ShowDownloads`, not `MoreLeaf`. No claim both routes render
the same container.

## Navigation closing + return

`Navigate` closes `PlayerView` if active; `_navigatingFromPlayer`; `_playerView.Close`.
`PlayerView.BackRequested`; `OnPlayerBack`. `MainWindow._returnView`.
`ShowPlayerAsync` sets `_returnView` if player wasn't active; `MainWindow.OnGuideCatchup`.
`MainWindow` `ShellViewbox.Visibility` toggles. `_playerView`, `_active`.
`ShellViewbox`, `ProgressToast`. No claim full per-view back stack. `PlayerView`
has `GoLiveAsync`. `PlayerView.OnPlayerBack`. `MainWindow.Navigate`.
No claim `GuideView` / `MoviesView` maintain own history.

## Source + settings navigation

`SettingsView` inside `SettingsPanel`. `SettingsCatalog`, `SettingsCatalog.Leaves`,
`SettingsCatalog.FindLeaf`, `Slug`. `Render`, `RefreshAsync`. Source management
`Settings.Playlists`, `OnAddPlaylist`, `OnAddSourceTypeHere`, `OnAddSourceBack`;
`AddPlaylistAsync`. Xtream / M3U / Stalker kind. `AddSourceKindButton`.
`OpenFileDialog`. `SettingsView`.
`MoviesView`, `GuideView`, `LiveView`. `MoreView`. `LocalSyncView`. `PairDeviceWindow`,
`SyncDevicesWindow`, `BackupPasswordWindow`, `BackupPreviewWindow`, `UpdateWindow`,
`ChannelChoiceWindow`, `PinPrompt`. No invented `SourceManagementView`.
See [Source Management](Source-Management).

**Home trending empty state.** `ShowTrendingEmptyState` shows `HeroEmptyAction`
when `home_trending` is enabled. `MainWindow.OnHeroEmptyAction`
(`MainWindow.xaml` `HeroEmptyAction.Click`; `MainWindow.xaml.cs` handler) calls
`EnsureSettingsView().OpenTmdbApi()` and then `Navigate(ShellView.Settings)`.
`SettingsView.OpenTmdbApi` calls `OpenRoute("leaf:tmdb-api")`; `OpenRoute`
checks `SettingsCatalog.FindLeaf("tmdb-api")` and `FeatureVisibility.Leaf`
before selecting the existing `TMDB API` leaf (`tmdbKey`, `tmdb_resync`).
Source verified; no matching automated test or rendered test was found.

## Playback navigation

`MainWindow.OpenChannelAsync`, `OnGuideChannelRequested`, `OnLiveChannelRequested`,
`OnSportsAlert`, `PlayerView.ChannelRequested`, `ChannelNeighbour`. `FindChannelNeighbour`
searches `_channels`, `WatchKey`, `_currentChannel`. `PlayerView.ChannelRequested`
calls `OpenChannelAsync`. `PlayerView.ChannelNeighbour`. `PlayerView.PlayAsync`,
`PlayVodAsync`, `PlayCoreAsync`. `PlayerView.OnCatchup`, `PlayCatchupAsync`,
`OnTimeshiftBackward`, `OnTimeshiftForward`, `GoLiveAsync`. `GuideView` `CatchupRequested`
→ `OnGuideCatchup`. `MoviesView.PlaybackRequested` → `OnVodPlaybackRequested`.
`MoviesView.FindNextEpisodeAsync`, `PlayEpisodeAsync`. `PlayerView._vodNext`.
`MainWindow._returnView`. `MainWindow._navigatingFromPlayer`. No claim `PlayerView` navigates
`ShellView` itself; `MainWindow` does. No claim live `Next` / `Previous` uses VOD.
`SportsView`. `Home`. No DRM bypass. See [Playback and EPG](Playback-and-EPG).

## Keyboard + mouse + focus

- `MainWindow.OnKeyDown`. Verified `Ctrl+D1` → Home in read excerpt.
  Full shortcut table not invented. Source `F1`, `F2`, etc. in tests / comments
  not automatically proof keyboard binding. `Ctrl`, `Alt`, `Shift`, `ModifierKeys`
  only where actual handler checks. `SearchBox`. `Dispatcher.BeginInvoke`.
- `PlayerView` `OnKeyDown`, `OnMouse*`, `OnMouseWheel`, `OnMouseMove`,
  `OnMouseDown`, `OnMouseUp`, low-level `WH_MOUSE_LL`, `WmMouseMove`,
  `WmLButtonDown`, `WmLButtonUp`, `WmRButtonDown`, `WmMouseWheel`. Verified
  `WH_MOUSE_LL=14`, `WmMouseMove=0x0200`, `WmLButtonDown=0x0201`,
  `WmLButtonUp=0x0202`, `WmRButtonDown=0x0204`, `WmMouseWheel=0x020A`.
  `OnMouseActivity`. Low-level hook `_mouseProc`, `_mouseHook`; drag state
  `_windowDragOrigin`, `_windowDragLast`, `_windowDragRect`, `_windowDragActive`.
  Volume / brightness + overlay + window drag. No claim all shortcuts listed.
- `MpvPlayer` raw mpv keyboard / mouse disabled (`input-default-bindings=no`,
  `input-vo-keyboard=no`); WPF handles interaction. `HwndHost`. Focus restoration
  beyond `SearchBox.Focus` not claimed. `MainWindow` `Automation`, `AutomationProperties`.
- **Mouse Back (XButton1).** Global back press support is in `Views/BackNavigation.cs`;
  it does not add a second navigation implementation.
  - **Lifecycle.** `App.OnStartup` calls `BackNavigation.Register`; `App.OnExit`
    calls `BackNavigation.Unregister`. `Register` installs one `UIElement`
    `Mouse.PreviewMouseDownEvent` class handler with `handledEventsToo=true`
    (`OnPreviewMouseDown`), covering `MainWindow`, secondary windows, dialogs
    and Popup content trees. It also installs a `WH_MOUSE_LL` (`14`) low-level
    mouse hook. `Unregister` removes the low-level hook; removal of the WPF
    class handler isn't claimed. `Register` itself is safe to call again.
  - **Press recognition + no double execution.** `IsBackPress` accepts only
    `MouseButton.XButton1` with `MouseButtonState.Pressed`. XButton2, Left /
    Right, released presses and already `Handled` WPF presses aren't back
    presses. `ProcessBackPress` runs only when `sender` is
    `HighestUiElement(source)`, so tunneling ancestors don't execute repeatedly.
    A consumed low-level-hook press returns `1` for XButton1 down;
    `_swallowedUpPending` causes matching XButton1 up to be swallowed; hook
    presses for other buttons pass through. Secondary-window presses are left
    to the normal WPF route rather than intercepted by the surface hook.
  - **Scope + eligibility.** `ResolveBackButton` searches the current visual
    tree from `GetRoot(source)`; it doesn't cross Window / Popup / visual-tree
    boundaries, and logical-only leaves are pruned. Non-visual sources are
    handled safely. Candidates must derive from `ButtonBase`, have attached
    `BackNavigation.IsBackButton="True"`, and be visible + enabled together with
    every ancestor up to the searched root. Hidden / collapsed / disabled
    buttons are ignored. `GetRoot`, `EnumerateTree`, `VisualRootOf`, `GetParent`.
  - **Ranking.** Highest `BackNavigation.Priority` wins; equal priority chooses
    deeper `DepthOf`; equal priority + depth chooses first document order.
    `Priority` defaults to `SectionPriority`. Production priority inventory:
    `OverlayPriority=100`, `PanelPriority=90`, `SubViewPriority=80`,
    `PlayerPriority=60`, `SectionPriority=50`, `MenuPriority=10`. No eligible
    marked button returns `false`; unmarked buttons are never triggered.
  - **Execution.** `ExecuteButton` invokes `ButtonBase.OnClick` once through its
    original pipeline: `Click` handlers plus `ICommand`, `CanExecute`,
    `CommandParameter` / `Execute`; a command whose `CanExecute` is false doesn't
    execute. `TryHandleBack` returns `true` only when a marked eligible button
    was chosen.
- **Verified marked Back inventory.**
  - `ChannelChoiceWindow.CloseButton`, priority 100 → `OnClose` → `Cancel`;
    `DialogResult=false`, `Close`. `OnChannelClicked`, which uses `DialogResult=true`,
    isn't triggered by Back.
  - `SettingsView` sheet dismiss, priority 100 → `OnDismissSheet`; `SheetOverlay`.
  - `SettingsView`, runtime-created profile editor back (`profileBack`),
    priority 90; returns to the profile list by clearing `selected` / `adding`
    and calling `Render`. Dynamic `BackNavigation.SetIsBackButton` +
    `BackNavigation.SetPriority`; no caption / `IsCancel` matching.
  - `PlayerView` panel-close buttons on Aspect / Info / Sources / AudioTracks /
    SubtitleOptions, priority 90 → `OnClosePanels` → `ClosePanels` +
    `ShowOverlay`. `PlayerOverlay` panels and header share the Popup tree.
  - `GuideView.CloseDetailsButton`, priority 90 → `OnCloseDetails`; clears
    `_selected.IsSelected` / `_selected`, collapses `DetailsPanel`.
  - `SportsView`, Game back + Multiview back, priority 90 → `OnGameBack`,
    `OnMultiviewBack`. `OnGameBack` `StopMultiviewAsync`, `ShowPanel(HubPanel)`,
    `LoadHubAsync`; `OnMultiviewBack` `StopMultiviewAsync`,
    `ShowPanel(GamePanel)`. `ShowPanel` keeps production panels mutually exclusive.
  - `DownloadsView.CloseButton`, priority 90 → `OnClose` → `_close`; `MoviesView`
    constructs `DownloadsView` with `CloseDownloads`, which clears `DetailHost`,
    collapses it and clears `_downloads`. `MoviesView`.
  - `MovieDetailView.BackButton`, priority 80 (`SubViewPriority`) → `OnBack`
    → `_back`; shared `MovieDetailView` covers Movies + Series contexts.
  - `PlayerView.BackButton`, priority 60 → `OnBack` → `Back`; error-panel
    Back, priority 60 → `OnBack`. Both ultimately reach `Back`, which
    `ReportVodProgress(force: true)`, `RestoreWindowMode`, cancels `_epgLoad`,
    `StopAsync`, clears `_active`, `_host.SetVisible(false)`, `ClosePanels`,
    closes `PlayerOverlay`, `Visibility = Visibility.Collapsed`, stops
    `_idleTimer` / `_startTimer`, and raises `BackRequested`.
    `MainWindow.OnPlayerBack` → `Navigate(_returnView)`;
    `MainWindow._navigatingFromPlayer` guards re-entry. `OnPlayerBack`.
  - `SettingsView.BackButton`, `SettingsView.SettingsBackButton`, priority 50 →
    `OnBack`; `MoreBackButton`, priority 10 → `OnBackToMore`. On an
    `AddSourcePanel`, `OnBack` → `OnAddSourceBack`; otherwise `OnBack` →
    `ShowRoot`. `OnBackToMore` → `BackToMoreRequested` → `Navigate(ShellView.More)`.
    `OnDismissSheet` cancels `_testCts`, calls `_services.CancelMeasurement()`,
    `HideSheet`.
  - `MoreLeafView.BackButton`, priority 50 → `OnBack` → `BackRequested` →
    `Navigate(ShellView.More)`. `LocalSyncView`, priority 50 → `OnBack` →
    `BackRequested` → `Navigate(ShellView.More)`; leaving `LocalSync` stops
    `StopHosting`. `LocalSync`.
  - Other verified marked back buttons are not inferred from captions; only
    explicitly marked `ButtonBase` instances above are claimed.
- **Player non-visual surfaces.** `MainWindow` registers
  `BackNavigation.NonVisualSurfacePressHandler = _playerView.TryHandleMouseBackPress`.
  `PlayerView.TryHandleMouseBackPress` handles presses where `PreviewMouseDown`
  can't reach overlay content because of native-airspace / transparent-Popup
  fall-through (`VideoHost`, `PlayerOverlay`, `OverlayRoot`). It returns `false`
  when `_active` is false. When active:
  - if `PlayerOverlay.IsOpen` and `BackNavigation.TryHandleBack(OverlayRoot)`,
    return `true`; visible panel-close (90) wins before Player Back (60);
  - otherwise execute `BackButton` and return `true`. With the overlay hidden,
    this executes header Back; with it open and no panel, panel-first-then-back
    is stepwise across presses. `OnClosePanels`, `Back`. Player `Escape`
    (`HandleKeyDown`, `MainWindow.OnKeyDown`) first `ClosePanels` +
    `ShowOverlay` when `AnyPanelOpen`, else `Back`; Mouse Back uses the currently
    visible marked button + `Priority`, matching stepwise unwinding, not a new
    keyboard binding.
- **Automated tests.** `tests/OwnTV.Desktop.App.Tests/BackNavigationTests.cs`
  (`BackNavigationTests`): XButton1-only recognition; once-only dispatch;
  marked / visible / enabled filtering; root + Popup + logical-tree boundaries;
  `ColumnDefinition` safety; priority / depth / document-order; Click + command
  (`CanExecute`, `CommandParameter`); Player header/error + panel precedence;
  Player Popup vs shell isolation; Settings-style `100` → `90` → `50` → `10`
  unwind; Sports panels; dynamic profile button; runtime-created button;
  `ShouldInterceptSurfacePress`; `IsXButton1` high-word XButton1 detection.
- No rendered keyboard test; mouse Back has in-process WPF tests, but no
  rendered physical-mouse test recorded. Player video / transparent Popup
  surfaces are source-verified; physical verification isn't claimed here.

## Localization + profile + feature visibility

`TranslationSource`, `OnLanguageChanged`. Navigation labels XAML bound through
`TranslationSource`. Hard-coded verified add-source labels in shown `SettingsView`
not claimed translated. `AppLanguages`. `Profile`. `CurrentProfile`.
`ProfilesChanged`. `OnProfilesChanged`. `ApplyFeatureVisibility`. `FeatureVisibility`.
`RolloutFeature`. `SettingsCatalog`. `GeneralSettings`. `FeatureFlags`. Kids /
PIN filtering doesn't change `ShellView` enum. Sports `RolloutFeature.F7`.
`MainWindow.LoadProfileAsync`, `OnProfileClick`. No claim per-profile navigation
history. See [Localization](Localization), [State Management](State-Management).

## Persistence + errors + cancellation

Navigation `_view` / `_returnView` transient, not SQLite. Persisted UI
`SqliteUiSettings`, `UiPreferences`, `live_opens_in`, `sources.*`, etc.;
actual storage type `SqliteUiSettings`. `UiPreferences`, `SaveUiPreferencesAsync`.
`CatalogChanged`, `EpgChanged`, `ProfilesChanged`, `GeneralSettingsChanged`.
`AppLogger`, `SetStatus`, `ShowStatus`, `ShowError`, `MessageBox`. `async void`.
`CancellationToken`, `_reload`, `_epgLoad`, `_refreshCts`, `_loadCts`. `_reload`
cancelled on catalog reload where implemented. No claim navigation awaits all
fire-and-forget work. No claim cancellation on navigating away except verified
`PlayerView._epgLoad`, `_refreshCts`, `_loadCts`, `GuideView`, `MoviesView`.
No secrets.

## Tests

`DesktopContractTests`, `F8RolloutTests`, `MainWindow` references in tests,
`SettingsCatalog`, `MoreLeafKind`, `Navigation`, `VodPinTests`, `ProfileManagerTests`.
**`BackNavigationTests`** (`tests/OwnTV.Desktop.App.Tests/BackNavigationTests.cs`)
covers the verified Mouse Back contract above; `BackNavigationTests` uses STA WPF
elements, synthetic routed events for rejected presses, and pure predicates
where a synthetic pressed XButton1 cannot represent physical OS button state.
No rendered navigation test. Full automated suite result in Build and Testing;
no test name invented. No claim Mobile navigation component tests apply.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Core has no Mobile shell navigation. | `MainActivity`, shell, bottom bar / floating rail, `AddSource`, `More`, `Settings`, `Guide`, `Live`, `Movies`, `Series`, `Sports`, `Player`, `Downloads`, `Profiles`, navigation-compose. | Single `MainWindow`, `ShellView`, `PlayerView`, `More*`, `Settings*`. | Partially verified | No Compose `Navigation`, no `Route`, no claim pixel parity; different route names. | Rendered navigation test + route inventory. |

**Mouse Back comparison.** Upstream Core `core-1.0.72`
(`2f5ff5368fd9218511a7632f44a3a97847aca359`) has no verified WPF shell;
relevant inspected `core/src/main/java/tv/own/owntv/core/settings/RemoteShortcuts.kt`
protects `KeyEvent.KEYCODE_BACK`, but no matching `XButton1` resolver was found;
Core `RemoteShortcuts` doesn't prove mouse parity. Verified OwnTV Mobile commit
`04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` uses scoped `BackHandler`, e.g.
`ui/player/PlayerScreen.kt` `BackHandler(onBack=stopAndExit)` +
`BackHandler(enabled=locked)`, `ui/player/PlayerSheets.kt`
`BackHandler(onBack=onDismiss)`, `ui/components/MobileSheetHost.kt`
`PredictiveBackHandler`, `ui/screens/settings/SettingsScreen.kt`
`LocalOnBackPressedDispatcherOwner` / `OnBackPressedDispatcher`, and screens /
dialogs with `BackHandler`; no matching `XButton1` name was found in inspected
`app/src/main`. Android back routing isn't evidence of Windows XButton1
resolution. Windows verified `BackNavigation` source + `BackNavigationTests`;
rendered hardware parity isn't claimed. No parity-status change.

## Known limitations

- No complete keyboard shortcut list; verified XButton1 Mouse Back inventory,
  but no complete other-mouse-gesture list, focus inventory, back-stack audit,
  accessibility check, rendered test, or real-device test.
- No claim `MoreLeafKind.LocalSync`, `MoreLeafKind.Settings`, `ShellView.Downloads`,
  separate `SeriesView`, separate `DownloadsView`, `SourceManagementView`.
- No claim `DownloadsView` route separate from `MoviesView`; verified
  `OnNavigateDownloads`, `MoreLeafKind.Downloads`, `DownloadsView` construction
  differences.
- No claim `HeroVersions` implemented; `HeroVersions` has no verified action.
  The separate `HeroEmptyAction` verified above isn't `HeroVersions`.
- `CatchupCorrectionMin`, `Catchup`, `CatchupType`, `CatchupSource`, `CatchupDays`,
  `CatchupPreferHls`, `CatchupSource`, `CatchupType`, `CatchupCorrectionMin`
  aren't navigation; no claim.
- No ADR; this documentation task doesn't modify application source.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `fc2ee555315cee4fcf1d9e14cf7c7a4c8d8f54e6`; **verification:** Verified
  for `ShellView`, `Navigate`, triggers, Mouse Back, More / Player / source
  paths read; Partially verified for complete event / keyboard / mouse inventory.
- `src/OwnTV.Desktop.App/Views/MainWindow.xaml`; `MainWindow.xaml.cs`.
- `src/OwnTV.Desktop.App/Views/BackNavigation.cs`.
- `src/OwnTV.Desktop.App/Views/PlayerView.xaml`; `PlayerView.xaml.cs`.
- `src/OwnTV.Desktop.App/Views/{GuideView,MoviesView,MovieDetailView,MoreView,MoreLeafView,SettingsView,LiveView,SportsView,LocalSyncView,DownloadsView}.*`.
- `src/OwnTV.Desktop.App/Views/{MoreLeafKind,SettingsCatalog,PairDeviceWindow,SyncDevicesWindow,BackupPasswordWindow,BackupPreviewWindow,UpdateWindow,ChannelChoiceWindow,PinPrompt}.*`.
- `src/OwnTV.Desktop.App/App.xaml.cs`; `AppServices.cs`; `Localization/TranslationSource.cs`.
- `src/OwnTV.Infrastructure.Storage/{SqliteUiSettings,SqlitePlaylistPreferences,SqliteSourceFilterStore}.cs`.
- Relevant tests `BackNavigationTests`, `DesktopContractTests`, `F8RolloutTests`,
  `ProfileManagerTests`, `VodPinTests`.
- `tests/OwnTV.Desktop.App.Tests/BackNavigationTests.cs`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main`, `MainActivity.kt`, `ui/shell`, `ui/screens/settings`, `ui/navigation`, `README.md`.

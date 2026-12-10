# Navigation

## Purpose

Document verified OwnTV.Windows shell navigation, routes, callers, profile /
feature visibility, player interactions, More / Settings / LocalSync / Downloads
routing, source-page navigation, keyboard, state, persistence, errors,
cancellation, tests, upstream comparison, and limitations at commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

Single-window WPF shell `MainWindow`, no multi-window router. `ShellViewbox`,
panels. `MainWindow.Navigate(ShellView)`. `MainWindow.OnNavigate*`. `App`
creates one `MainWindow`. `PlayerView` overlays. No ASP.NET / WPF Frame
navigation, `NavigationService`, `Page`, `NavigationWindow`, or external router
verified. No claim browser-style history. `MainWindow._view`,
`MainWindow._returnView`, `MainWindow._navigatingFromPlayer`.
See [Windows Architecture](Windows-Architecture.md).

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
See [Source Management](Source-Management.md).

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
`SportsView`. `Home`. No DRM bypass. See [Playback and EPG](Playback-and-EPG.md).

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
- No rendered keyboard / mouse test.

## Localization + profile + feature visibility

`TranslationSource`, `OnLanguageChanged`. Navigation labels XAML bound through
`TranslationSource`. Hard-coded verified add-source labels in shown `SettingsView`
not claimed translated. `AppLanguages`. `Profile`. `CurrentProfile`.
`ProfilesChanged`. `OnProfilesChanged`. `ApplyFeatureVisibility`. `FeatureVisibility`.
`RolloutFeature`. `SettingsCatalog`. `GeneralSettings`. `FeatureFlags`. Kids /
PIN filtering doesn't change `ShellView` enum. Sports `RolloutFeature.F7`.
`MainWindow.LoadProfileAsync`, `OnProfileClick`. No claim per-profile navigation
history. See [Localization](Localization.md), [State Management](State-Management.md).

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
No rendered navigation test. Full automated suite result in Build and Testing;
no test name invented. No claim Mobile navigation component tests apply.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Core has no Mobile shell navigation. | `MainActivity`, shell, bottom bar / floating rail, `AddSource`, `More`, `Settings`, `Guide`, `Live`, `Movies`, `Series`, `Sports`, `Player`, `Downloads`, `Profiles`, navigation-compose. | Single `MainWindow`, `ShellView`, `PlayerView`, `More*`, `Settings*`. | Partially verified | No Compose `Navigation`, no `Route`, no claim pixel parity; different route names. | Rendered navigation test + route inventory. |

## Known limitations

- No complete keyboard shortcut list, mouse gesture list, focus inventory,
  back-stack audit, accessibility check, rendered test, or real-device test.
- No claim `MoreLeafKind.LocalSync`, `MoreLeafKind.Settings`, `ShellView.Downloads`,
  separate `SeriesView`, separate `DownloadsView`, `SourceManagementView`.
- No claim `DownloadsView` route separate from `MoviesView`; verified
  `OnNavigateDownloads`, `MoreLeafKind.Downloads`, `DownloadsView` construction
  differences.
- No claim `HeroVersions` implemented; rendered Home button has no verified action.
- `CatchupCorrectionMin`, `Catchup`, `CatchupType`, `CatchupSource`, `CatchupDays`,
  `CatchupPreferHls`, `CatchupSource`, `CatchupType`, `CatchupCorrectionMin`
  aren't navigation; no claim.
- No application source changes or ADR.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for `ShellView`, `Navigate`, triggers, More / Player / source paths read;
  Partially verified for complete event / keyboard inventory.
- `src/OwnTV.Desktop.App/Views/MainWindow.xaml`; `MainWindow.xaml.cs`.
- `Views/{PlayerView,GuideView,MoviesView,MoreView,MoreLeafView,SettingsView,LiveView,SportsView,LocalSyncView}.*`.
- `Views/{MoreLeafKind,SettingsCatalog,PairDeviceWindow,SyncDevicesWindow,BackupPasswordWindow,BackupPreviewWindow,UpdateWindow,ChannelChoiceWindow,PinPrompt}.*`.
- `src/OwnTV.Desktop.App/App.xaml.cs`; `AppServices.cs`; `Localization/TranslationSource.cs`.
- `src/OwnTV.Infrastructure.Storage/{SqliteUiSettings,SqlitePlaylistPreferences,SqliteSourceFilterStore}.cs`.
- Relevant tests `DesktopContractTests`, `F8RolloutTests`, `ProfileManagerTests`, `VodPinTests`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main`, `MainActivity.kt`, `ui/shell`, `ui/screens/settings`, `ui/navigation`, `README.md`.

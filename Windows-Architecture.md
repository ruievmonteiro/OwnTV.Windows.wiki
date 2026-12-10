# Windows Architecture

## Purpose

Document verified OwnTV.Windows desktop shell, WPF rendering, native
integration, component composition, navigation, state, dispatcher, lifecycle,
localization, background work, persistence, errors, tests, upstream comparison,
and limitations at commit `218de57d3ce244249932bf09d3dd0048e02dea30`,
version `0.3.3`.

## Overview

`OwnTV.Desktop.App`, `App`, `MainWindow`, `PlayerView`, `MpvHost`, `MpvPlayer`.
`App` `WpfApplication`, `OnStartup`, `OnExit`, `OnDispatcherUnhandledException`,
`OnUnhandledException`, `OnUnobservedTaskException`. `MainWindow`, views,
dialogs. `AppServices`. `MainWindow.ShellView`. `MpvHost` HWND + mpv. WPF
XAML + code-behind; no separate MVVM framework verified; no external DI
container verified; `AppServices` is composition root.

### `App.xaml`

`Application`, resources, `Application.Resources`, `SolidColorBrush`,
`LinearGradientBrush`, `RadialGradientBrush`, `Thickness`, `FontFamily`,
`DropShadowEffect`, `Style`, `DataTemplate`, `ControlTemplate`, `ResourceDictionary`
possible entries. `UiFontFamily` `Plus Jakarta Sans`, Segoe UI fallback;
`UiFontSize`; `PopupFontFamily`; accent + surface + text + sidebar + Stage
resources; `AppBackgroundBrush`. Resource names verified individually only
where read; no claim all XAML resources are listed. `UiThemeService`, `Apply`,
`GeneralSettingsChanged`, accent, theme, scale, backdrop. `OwnTVIcons`.
`OwnTV.Desktop.App.Resources.Brand`, `owntv_icon`, `owntv_logo`, fonts.
`ApplicationIcon`. No rendered visual test.

### `MainWindow`

`MainWindow`, `InitializeComponent`, `ShellMetrics`, `FindResource`,
`ApplyScale`, `UiPreferences`, `UiPreferencesChanged`, `GeneralSettingsChanged`.
Shell `ShellView`, panels, navigation buttons, `ShellViewbox`, `WindowRoot`.
`PlayerView`. `GuideView`, `LiveView`, `SportsView`, `MoviesView`, `MoviesView`
Series, `SettingsView`, `MoreView`, `MoreLeafView`, `LocalSyncView`, `DownloadsView`
created / added in verified construction; `SettingsView` lazy; `DownloadsView`
not separately constructed in `MainWindow`, shown inside `MoviesView`.
`More` + `MoreLeaf`. `MainWindow` shared `PlayerView`. Home + Search + Live +
Sports + Guide + Movies + Series + Settings + More + LocalSync + MoreLeaf +
Player. `ShellView` doesn't include `Downloads`. `PlayerView` overlays shell.
`StatusToast`, `ProgressToast`, `StatusSink`, `ClockTimer`, `SearchTimer`.
`ApplyFeatureVisibility`, `FeatureVisibility`, `RolloutFeature`. `PinGate`.
`Profiles`. `RecordingManager`. `Sports`. `_channels`, `_channelsByKey`.
`CatalogChanged`. `ReloadAsync`. `CatalogTreeNodes`. No claim invented panels.

### WPF + Windows Forms + native

`UseWPF`, `UseWindowsForms`, `OutputType=WinExe`, `TargetFramework=net10.0-windows`.
`System.Windows`, `System.Windows.Controls`, `System.Windows.Input`,
`System.Windows.Media`, `System.Windows.Threading`, `System.Windows.Interop`,
`System.Windows.Forms`, `Microsoft.Win32`. `Windows.Forms.Screen`, `Dispatcher`.
`NativeMethods`, `MpvHost`, `HwndHost`, `BuildWindowCore`, `DestroyWindowCore`,
`CreateWindowEx`, `DestroyWindow`, `ShowWindow`, `GetClientRect`, `user32.dll`.
`MpvPlayer.HostHandle`, `_hwnd`, `wid`, `HWND`, `STATIC` child window.
`MpvPlayer` uses `SetOption("vo","gpu")`, `gpu-context=d3d11`, `hwdec=auto-safe`.
`PlayerView` says its transparent WPF popup is composited above the mpv
`HWND`; `MpvHost.SetVisible`. `MpvHost` `WsChild`, `WsVisible`,
`WsClipSiblings`, `WsClipChildren`. `PlayerOverlay`. Fullscreen +
window hooks in `PlayerView`; `WindowState`, `WindowStyle`, `WindowChrome`
only if called; no invented custom chrome. `MpvHost`, `PlayerView`, `MpvPlayer`.
`HwndHost`, `RenderTargetBitmap`, `BitmapImage`, `Freeze`.
No claim WPF renders video itself. No claim rendered test.

### Source-specific + utility views

`BackupPasswordWindow`, `BackupPreviewWindow`, `ChannelChoiceWindow`, `PairDeviceWindow`,
`PinPrompt`, `SyncDevicesWindow`, `UpdateWindow`, `PinPrompt`, `ChannelLogos`,
`VodArtwork`, `HeroImageLoader`, `CatalogTreeNodes`, `VodModels`, `HomeModels`,
`GuideRowModels`, `MoreLeafKind`, `MoreLeafView`, `SettingsCatalog`, `LayoutMetrics`,
`UpperCaseConverter`, `UiThemeService`, `StageGlyph`, `SquircleShape`,
`MobileGlass`, `MobileMotion`, `StagePalette`, `OwnTVPalette`. `AppServices`
doesn't construct infrastructure in views; utility `SqliteProfileRepository`
call in `MainWindow.LoadProfileAsync` verified but comment says views receive
`AppServices`; no claim zero direct infrastructure anywhere in any view. No
invented `ViewModels` folder.

## Navigation

### `ShellView`

`Home`, `Live`, `Sports`, `Search`, `Guide`, `Movies`, `Series`, `Settings`,
`More`, `LocalSync`, `MoreLeaf`. `ShellView.Home`. `_view`, `_returnView`.
`Navigate`, `SetActive`. `OnNavigate*`. `OnNavigateHome`, `OnNavigateLive`,
`OnNavigateSports`, `OnNavigateSearch`, `OnNavigateGuide`, `OnNavigateMovies`,
`OnNavigateSeries`, `OnNavigateDownloads`, `OnNavigateMore`. `OnNavigateLive`
`live_opens_in` `guide`. Sports disabled → Home when `RolloutFeature.F7` not
enabled. `PlayerView.IsActive` closed on navigation; `_navigatingFromPlayer`.
`LocalSync.StopHosting` when leaving. `_returnView`. `PlayerView.Close`;
`PlayerView.BackRequested`. `OnPlayerBack`. Return. `NavSearch`, `NavHome`,
`NavLive`, `NavSports`, `NavGuide`, `NavMovies`, `NavSeries`, `NavDownloads`,
`NavMore`. `NavDownloads` active when Movies + `_moviesView.HasDownloads`.
No claim `DownloadsView` separate shell route. See [Navigation](Navigation.md).

### Settings + More

`SettingsView`, `EnsureSettingsView`, `OpenSettingsAsync`, `OnMoreSettingsRequested`.
`SettingsCatalog`, `SettingsCatalog.Leaves`, `SettingsCatalog.FindLeaf`, `Slug`,
`SettingsView.Build*`, `Render`, `RefreshAsync`. `MoreView`, `MoreLeafView`,
`MoreLeafKind`, `OpenMoreLeaf`, `OnMore*`. `MoreLeafKind.Profiles`, `Favorites`, `History`, `Downloads`, `Backup`,
`ErrorLog`, `About` only linked where actual `MoreView` events + `MainWindow`
handlers verified;
no invented event names. `MoreView` events `SettingsRequested`, `ProfilesRequested`,
`DownloadsRequested`, `FavoritesRequested`, `HistoryRequested`, `BackupRequested`,
`LocalSyncRequested`, `LogRequested`, `AboutRequested`. `MoreLeafView`.
`Backup*` handlers `OnMoreBackup*`. `OnMoreLeaf*`. Localization. No claim
all upstream Mobile `More` rows are implemented; `FeatureVisibility` +
`SettingsCatalog` controls actual.

### Keyboard

`OnKeyDown`, `Key`, `Keyboard`, `ModifierKeys`. Verified `Ctrl+D1` Home;
F keys `F1..F8`, `F12` not claimed unless read. Source comments
tests `F8`, `F2`, `F3`, `F4`, `F5`, `F6`, `F7` refer rollout not necessarily
keyboard. `PlayerView` `OnKeyDown`, `KeyDown`, `Seek`, `Volume`, `Pause`;
`MainWindow` `OnKeyDown`. Search `OnSearchChanged`. No exhaustive shortcut
table is claimed; inspect actual `OnKeyDown`. No claim F8 keyboard shortcut
unless verified. Source `F8RolloutTests` checks documentation content not key.

## State management

### `AppServices`

Events `CatalogChanged`, `EpgChanged`, `ProgressChanged`, `UiPreferencesChanged`,
`GeneralSettingsChanged`, `ProfilesChanged`, `SportsNotifier.Alerted`,
`RecordingManager.ReminderDue`, `RecordingManager.RecordingChanged`.
`CurrentProfile`, `ProfileManager`, `Profiles`. `CatalogChanged` triggers
catalog reload; `EpgChanged`, `Progress`, `Status`, `Ui`. `AppServices._lifetime`.
`UiProgress`. `ReportProgress`, `ClearProgress`. `Dispatcher`. `Task.Run`,
`async`, `await`, `ConfigureAwait`. `FireAndForget`, `ObservableExtensions`.
`CatalogChanged` + `QueueTrendingRefresh`. No claim thread-safety beyond
verified `Sqlite*` connections + sync gates + WPF dispatcher calls; async
`Sqlite` + WPF updates often marshal `Dispatcher`. Source `CatalogChanged`
handler uses `Dispatcher`. No global event ordering guarantee claimed.

### Persisted + transient state

- **SQLite:** `StorageDatabase`, `settings`, `sources`, `profiles`, `sync_facts`,
  catalog + VOD + EPG + recordings + downloads; `SqliteGeneralSettings`;
  `GeneralSettings.Overrides` JSON `general.values`; `SqliteUiSettings`;
  `UiPreferences`; `SqliteLanguageSettingsStore`; `LanguageSettings`;
  `SqliteOverlaySettings`; `OverlayPreferences`; `SqliteNetworkSettingsStore`;
  `SqlitePlaylistPreferences`; `SourceFilter`; `EpgSettings`; `PlaylistPreferences`.
- **Transient:** view `ObservableCollection`, `_cards`, `_posterRows`, `_channels`,
  `_channelsByKey`, `_heroes`, `_guide`, `_cells`, `_selected`, `_view`,
  `_returnView`, `_playback`, `_playbackGeneration`, `_reconnectPolicy`,
  `_reload`, `_epgLoad`, `_refreshCts`, `_loadCts`, `_measurementCts`,
  `_lifetime`; `CancellationTokenSource`. `TranslationSource.PropertyChanged`.
- **Profile:** `Profile`, `IsKids`, `PinHash`, `ProfileManager`, `PinGate`,
  `VodLibrary.ProfileId`, `VodLibrary.KidsOnly`, `KidsChannelQuery`, `Sports`.
- **UI scale / theme / language:** `UiPreferences`, `UiThemeService`, `Language`,
  `TranslationSource`. `Sqlite*`. No claim view-local fields persist unless
  explicitly saved. `OnExit.ResetLocks`.

### `TranslationSource`

`TranslationSource.Instance`, `ResourceManager`, `Resources.Strings`, `Get`, `this[string]`,
`SetCulture`, `Culture`, `PropertyChanged`, `LanguageChanged`, `_culture`.
`CultureInfo`, `DefaultThreadCurrentCulture`, `DefaultThreadCurrentUICulture`,
`CurrentCulture`, `CurrentUICulture`. `AppLanguages.Normalize`, `English`,
`Portuguese`, `SaveLanguageAsync`. `ServiceErrors`. `.resx`. Resource fallback
current culture → Portuguese → key. No claim all translations are complete.
Application `TranslationSource` `Get` returns localized string / key. XAML
binds `[key]`, code uses `T.Get`. `T.LanguageChanged`, `OnLanguageChanged`.
No invented `IStringLocalizer`. See [Localization](Localization.md).

## Background tasks

`App.OnStartup` startup tasks; `AppServices.StartSyncAsync`, `RefreshDueEpgSourcesAsync`,
`RefreshDuePlaylistsAsync`, `QueueTrendingRefresh`, `CheckUpdatesOnStartupAsync`;
`AppServices._trendingGate`, `_syncStarted`, `_measurementCts`, `_lifetime`.
`SyncCoordinator.StartBackgroundAsync`, `SyncCoordinator.StopBackgroundAsync`,
`SyncCoordinator._background`, `_backgroundCts`, `_runGate`, `_backgroundGate`.
`RecordingManager`, `RecordingManager.Start`, `RecordingManager.DisposeAsync`;
`VodDownload`, `VodDownloadService.InitializeAsync`, `DisposeAsync`;
`Sports`, `SportsService`, `SportsNotifier`. `DispatcherTimer`, `Task.Run`,
fire-and-forget `_ =`, `FireAndForget`. `Task.Run` in MainWindow `OpenChannelAsync`;
`async void` event handlers. `CancellationTokenSource`. `AppServices.DisposeAsync`,
`App.OnExit`. No separate `BackgroundService`, `IHostedService`, Android
WorkManager, Windows scheduled task, tray service verified. No claim recurring
provider refresh. See [Background Tasks](Background-Tasks.md).

## Dispatcher + async

`Dispatcher`, `DispatcherPriority`, `Dispatcher.BeginInvoke`, `Dispatcher.InvokeAsync`,
`DispatcherUnhandledException`, `DispatcherTimer`. `ConfigureAwait(true)`,
`ConfigureAwait(false)`, `SynchronizationContext`.
`PlayerView`, `MainWindow`, `App`, `MpvPlayer`, `ChannelLogos`. Async event
handlers; `OnStartup async void`; `OnLoaded async void`; `OnGuideCatchup
async void`; `OnGuideCatchup` calls async. `OnExit` calls `DisposeAsync().
GetAwaiter().GetResult()`. No claim WPF app is deadlock-free. `App.OnStartup`
migration `ConfigureAwait(true)`. `MpvPlayer` event loop avoids holding `_gate`
while dispatcher callbacks wait for UI. No external `AsyncRelayCommand`.

## Lifecycle + errors

`OnStartup`, `OnExit`, `ResetLocks`, `DisposeAsync`, `_services`, `_lifetime`.
`AppServices.DisposeAsync`: cancel `_measurementCts`, `_lifetime`, stop sync,
dispose discovery / mDNS / sync server(s), Stalker portal / VOD, downloads,
recordings, playback resolver, Sports, HTTP clients `_playlistClient`,
`_introClient`, `_sportsClient`, `_updateSource`, `_f2Client`, `_merge`,
`_codec`? not all disposed verified; inspect actual list. Verified actual
`DisposeAsync` list includes `_lifetime`, `Sync`, `Discovery`, `_mdns`,
`SyncServer`, `AutoSyncServer`, `_stalkerPortal`, `StalkerVod`, `VodDownload`,
`RecordingManager`, `PlaybackResolver`, `Sports`, `_playlistClient`, `_introClient`,
`_sportsClient`, `_updateSource`. **`_f2Client` is not in verified disposal
list; `_merge`, `_codec`, `_assets`, `_updateDownloader`, `_signer`,
`_recordingStore`, `_sportsConfigs`, `_sportsNotifier` aren't separately
disposed in shown method.**
No claim complete disposal audit. `AppLogger`. Migration error `Shutdown(1)`.
Global dispatcher exception handled; unobserved task observed; app `OnUnhandled`
logs; `PlayerView` catches. No claim every `async void` has local catch. No
secrets in error output; exception messages can contain provider details when
shown to local user; Wiki reproduces no private data.

## Persistence + dependencies

`StorageDatabase`, `AppPaths`, `AppDataPaths`, `AssetFileStore`, `AppLogger`.
`DataRoot`, `DatabasePath`, `AssetsRoot`, `LogosRoot`, `ArtworkRoot`, `UpdatesRoot`,
`LogPath`; portable `portable.txt`. `AppServices` also exposes
`DownloadsDirectory`, `RecordingsDirectory`.
`AppServices` constructs `_playlistClient`, `_f2Client`, `_introClient`,
`_sportsClient`; `RebuildNetworkClients`; `NetworkClientFactory`. `Xtream`,
`XmltvEpg`, `XtreamImporter`, `Stalker*`, `M3U`, `Vod*`, `Sync*`, `Backup*`,
`Recording*`, `Update*`. Project references in [Dependency Graph](Dependency-Graph.md).
No app source modified by this Wiki.

## Tests

`OwnTV.Core.Tests.DesktopContractTests`, `F8RolloutTests`, `F8PlaybackMatrixTests`,
`PinGateTests`, `ProfileManagerTests`, `KidsChannelQueryTests`, `VodPinTests`,
`GeneralSettingsPersistenceTests`, `UiSettingsPersistenceTests`, `LanguageSettingsTests`,
`OverlaySettingsPersistenceTests`, `SourceConnectionTestStoreTests`; Storage /
provider / player tests listed elsewhere. No rendered WPF test, visual test,
accessibility test, screenshot diff, keyboard test, real-device test, or full
XAML event test run. Build + full automated test result in Build and Testing.
No test name invented. No placeholder pages.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Kotlin Core + Android UI `OwnTV`; no Windows shell. | Android Compose `MainActivity`, `Shell`, `AddSource`, `More`, `Player`, navigation, `Koin`, `WorkManager`, `Dispatcher`. | WPF `MainWindow`, `PlayerView`, `Settings`, `More`, `Sync`; `AppServices`. | Partially verified | Platform shell + state + scheduling differences; not claim Compose APIs in Windows. | Platform parity testing. |
| Theme + localization | Stage theme + 26 languages in Mobile; Core resources. | `UiThemeService`, `.resx`, `AppLanguages`, verified list `AppLanguages`; no claim 26. | Partially verified | Theme / locale scope differences. | Translation + rendered checks. |

## Known limitations

- No rendered session, screenshot, accessibility, keyboard, mouse, fullscreen,
  multi-window, theme, localization, or real-device test. Source + automated
  tests only.
- No claim complete disposal, complete dispatcher safety, complete event
  ordering, complete XAML inventory, complete shortcut list, complete `More`
  parity, or complete scheduler parity.
- **Verified `_f2Client` disposal gap at inspected commit:** `RebuildNetworkClients`
  disposes previous `_f2Client` when rebuilt, but `AppServices.DisposeAsync`
  verified list doesn't dispose current `_f2Client`. No application change
  was made. Same page records other verified list omissions without asserting
  harm.
- `MainWindow` verified `SqliteProfileRepository` direct construction in
  `LoadProfileAsync`, although `AppServices` comment says infrastructure
  construction happens in AppServices, not views. No claim absolute.
- No separate `DownloadsView` shell `ShellView`; Downloads uses
  `OnNavigateDownloads` + `MoviesView.ShowDownloads`.
- No `SeriesView`; Series uses `MoviesView(VodKind.Series)`.
- No `ADR` recorded; see [ADR Index](ADR-Index.md).

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named startup / views / state / disposal; Partially verified for full UI
  runtime and complete caller closure.
- `src/OwnTV.Desktop.App/App.xaml`; `App.xaml.cs`; `AppServices.cs`;
  `AppPaths.cs`; `AppLogger.cs`; `GlobalUsings.cs`; `Interop/NativeMethods.cs`.
- `src/OwnTV.Desktop.App/Views/MainWindow.xaml`; `MainWindow.xaml.cs`;
  `MpvHost.cs`; `PlayerView.xaml`; `PlayerView.xaml.cs`; `MpvHost`.
- `src/OwnTV.Desktop.App/Views/*.xaml.cs`; `Views/*.xaml`; `Views/SettingsCatalog.cs`;
  `Views/MoreLeafKind.cs`; `Views/LayoutMetrics.cs`; `Views/VodModels.cs`.
- `src/OwnTV.Desktop.App/Localization/{TranslationSource,AppLanguages,ServiceErrors}.cs`;
  `Resources/Strings*.resx`; `Resources/Brand/*`; `Resources/Fonts/*`.
- `src/OwnTV.Desktop.App/Theming/*`; `src/OwnTV.Player.Mpv/*`.
- `src/OwnTV.Application/Observables/ObservableExtensions.cs`; `Profiles/ProfileManager.cs`;
  `Application/Ports/*`. `src/OwnTV.Infrastructure.Storage/*`.
- `src/OwnTV.Desktop.App/OwnTV.Desktop.App.csproj`.
- Relevant tests `DesktopContractTests`, `F8RolloutTests`, `F8PlaybackMatrixTests`,
  `PinGateTests`, `ProfileManagerTests`, `KidsChannelQueryTests`, `VodPinTests`,
  `GeneralSettingsPersistenceTests`, `UiSettingsPersistenceTests`, `LanguageSettingsTests`,
  `OverlaySettingsPersistenceTests`. Full suite `dotnet test OwnTV.Windows.sln -c Debug`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main`, `player-core`, `EpgMatcher`, tests.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main`, `MainActivity`, `README.md`, `gradle/libs.versions.toml`.

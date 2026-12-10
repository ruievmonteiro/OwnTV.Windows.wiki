# WPF Components

## Purpose

List verified WPF controls, custom components, dialogs, rendering helpers,
styles, XAML conventions, events, callers, persistence, error handling,
cancellation, tests, upstream comparison, and limitations at OwnTV.Windows
commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

`OwnTV.Desktop.App` `UseWPF`; XAML + code-behind. No separate MVVM framework
verified. `AppServices`. `UserControl`, `Window`, `HwndHost`, `ContentControl`, `StackPanel`, `Grid`,
`Border`, `Button`, `TextBox`, `PasswordBox`,
`ComboBox`, `CheckBox`, `ListBox`, `ListView`, `ScrollViewer`, `Image`,
`Popup`, `ToolTip`, `ContextMenu`, `Menu`, `MenuItem`. Actual XAML controls
are determined per view; no exhaustive XAML inventory claimed. No invented
control names.

## Shell views

`MainWindow`, `PlayerView`, `GuideView`, `LiveView`, `SportsView`, `MoviesView`,
`MovieDetailView`, `MoviesView`, `MoreView`, `MoreLeafView`, `LocalSyncView`,
`SettingsView`, `DownloadsView`, `Home`. `MainWindow`. `MoviesView` reused for
Movie / Series. `MoreLeafView`. `GuideView`. `PlayerView`. `MpvHost`.
No separate `SeriesView`. No `DownloadsView` `ShellView`. `MovieDetailView`.
`LiveView`. `SportsView`. `SettingsView`. `BackupPasswordWindow`,
`BackupPreviewWindow`, `ChannelChoiceWindow`, `PairDeviceWindow`, `PinPrompt`,
`SyncDevicesWindow`, `UpdateWindow`. `PinPrompt`. `PairDeviceWindow`. `PinGate`.
`MoreLeafKind`. `SettingsCatalog`. `SettingsCatalog.Leaves`. `SettingsView`.
No claim upstream Compose components map one-to-one.

## Catalog components

`CatalogTreeNodes`, `ChannelNode`, `ProviderNode`, `CategoryItem`,
`VodCard`, `VodModels`, `VodPlaybackRequest`, `VodMetadata`, `VodTitle`, `VodEpisode`.
`CatalogTreeNodes`. `Sqlite*Query`. `ChannelLogos`, `ChannelLogo`,
`ChannelLogoCache`, `ChannelLogoFallback`, `LogoRequest`, `VodArtwork`,
`HeroImageLoader`, `UpperCaseConverter`. `ChannelDisplayName`.
`CatalogText`. `PlaylistPillText`. `Rating`. `Hero` components `HomeHero`,
`HomeVodTile`, `HomeHero`, `HomeVodCard`, `HeroDots`, `HeroPlay`, `HeroTrailer`,
`HeroInfo`, `HeroFavorite`, `HeroVersions`, `HeroBackdrop`, `HeroTitleLogo`,
`HeroSynopsis`, `HeroMetadata`. **`HeroVersions` rendered but not implemented.**
No invented `PosterCard`. No rendered test.

## Player components

`PlayerView`, `MpvHost`, `PlayerOverlay`, `VideoHost`, `PlayerMetrics`, `MpvPlayer`;
`PlayerSettings`, `PlaybackState`, `PlaybackRequest`, `ResolvedPlayback`.
Player controls `Play`, `Pause`, `Stop`, `Rewind`, `Forward`, `CatchupButton`,
`RewindButton`, `ForwardButton`, `Catchup`, `Timeshift`, `GoLive`, `Speed`,
`Volume`, `Mute`, `Subtitles`, `SubtitleTrack`, `SubtitleDelay`, `Aspect`,
`Framing`, `Fullscreen`, `ExternalPlayer`, `Info`, `Skip`, `Previous`, `Next`
where actual XAML + handlers verified. Do not claim every listed control exists;
exact XAML wasn't exhaustively printed. Verified handler names include
`OnCatchup`, `OnTimeshiftBackward`, `OnTimeshiftForward`, `PlayCatchupAsync`,
`GoLiveAsync`, `OnPlayerBack`, `OnGuideCatchup`, `OnVodPlaybackRequested`.
`MpvHost`. No claim `PiP`, `Multiview`, `SoundOnly`, `DockedMiniPlayer`.
No claim video keyboard hooks `input-default-bindings` means WPF shortcuts off.

## Guide components

`GuideView`, `GuideRow`, `GuideCell`, `GuideGroup`, `GuideChannel`, `GuideRowModels`,
`CatalogTree`. `DayPicker`, `YesterdayButton`, `TodayButton`, `TomorrowButton`,
`TimeScroll`, `ChannelScroller`, `RowScroller`, `PageScrollBar`, `Category`,
`SearchBox`, `Now`, `Day`. `CatchupButton`, `ChannelChoiceWindow`, `DetailsPanel`.
`Tick`, `_minuteWidth`, `GuideRowHeight`, `GuideCellHeight`, `_cells`. `EpgPriority`.
No claim `DayChips`, `OnNowGrid`, `OnNowTimeline`, `ProfileScope`.
**Only verified grid**, no On Now / Timeline shapes verified. No rendered test.

## Settings components

`SettingsView`, `SettingsCatalog`, `SettingsLeafInfo`, `SettingsGroupInfo`,
`SettingSectionInfo`, `SettingsCatalog.Leaves`, `SettingsCatalog.FindLeaf`, `Slug`.
`AddSourceKindButton`, `AddSourceField`, `AddSourceSectionHeader`, `AddSourceSyncRow`,
`AddPlaylistAsync`, `OnAddPlaylist`, `OnAddSourceTypeHere`, `OnAddSourceBack`.
`CanonicalizeMac`, `IsValidPortalUrl`, `ReadSyncScope`, `ReadPlaylistRefresh`,
`SyncScopeChoice`. `SaveCatchupSourceAsync`, `LoadCatchupSourcesPanelAsync`.
`SaveEpgSettingsAsync`, `SaveProviderConfigAsync`, `UpdateSourceDetailsAsync`,
`SaveUiPreferencesAsync`, `SaveGeneralSettingAsync`, `SaveLanguageAsync`,
`SaveProxyAsync`, `SaveDnsAsync`. `PinPrompt`, `PinGate`. `MoreView`.
No claim all Core settings groups are exposed; `FeatureVisibility`, `RolloutFeature`,
`ApplyFeatureVisibility`. `SettingsView` source fields. No secrets output.

## More components

`MoreView`, `MoreLeafView`, `MoreLeafKind`. `MoreLeafKind` verified values:
`Favorites`, `History`, `Backup`, `ErrorLog`, `About`, `Downloads`, `Profiles`.
`LocalSync` and `Settings` are separate `MoreView` events / `ShellView` routes,
not `MoreLeafKind`. `OnMore*`, `OnMoreSettingsRequested`, `OnMoreProfilesRequested`,
`OnMoreDownloadsRequested`, `OnMoreFavoritesRequested`, `OnMoreHistoryRequested`,
`OnMoreBackupRequested`, `OnMoreLocalSyncRequested`, `OnMoreLogRequested`,
`OnMoreAboutRequested`, `OnMoreLeaf*`. `OpenMoreLeaf`. `MoreLeafView.BackRequested`.
`MoreLeafView.TitleRequested`, `ChannelRequested`, `BackupImportRequested`.
`Sqlite*`. No claim upstream all More rows.

## Theming + resources + localization

`UiThemeService`, `MobileGlass`, `MobileMotion`, `SquircleShape`, `StagePalette`,
`OwnTVPalette`, `StageGlyph`, `UiPreferences`. `DynamicResource`, `StaticResource`,
`SolidColorBrush`, `LinearGradientBrush`, `RadialGradientBrush`, `Geometry`,
`FontFamily`. `OwnTVIcons`, `Resources/Brand`, `Resources/Fonts`. `UiFontFamily`,
`UiFontSize`, `PopupFontFamily`, `PopupFontSize`, `AccentBrush`, `SurfaceBrush`.
`TranslationSource`, `.resx`, `AppLanguages`, `ServiceErrors`. No claim rendered
dark / light / accent / scale / font test. See [Localization](Localization.md).

## Events + commands + dispatcher

Code-behind `Click`, `SelectionChanged`, `TextChanged`, `KeyDown`, `Loaded`,
`Unloaded`, `SizeChanged`, `StateChanged`, `Closing`, `Closed`, `Mouse*`,
`Wheel`, `SourceInitialized`. `async void` event handlers. No `ICommand` /
`RelayCommand` verified for every view. `FireAndForget`, `ObservableExtensions`.
`Dispatcher`, `DispatcherTimer`, `Dispatcher.BeginInvoke`, `Dispatcher.InvokeAsync`.
Events `CatalogChanged`, `EpgChanged`, `ProgressChanged`, `GeneralSettingsChanged`,
`UiPreferencesChanged`, `ProfilesChanged`. No claim all events use `INotifyPropertyChanged`;
`TranslationSource` does; `MoviesView` uses `ObservableCollection`. No external
DI. `AppServices`. `CancellationTokenSource`.

## Error + cancellation + tests

Views call `AppLogger`, `SetStatus`, `ShowError`, `ShowStatus`, `MessageBox`,
`OnVodStatus`, `ServiceErrors`. `OperationCanceledException`, `CancellationToken`.
No claim all `async void` errors are handled locally; global `App` handlers are
backstop. No claim views are secret-free in runtime displays; no secrets in Wiki.
No rendered control test. `DesktopContractTests`, `F8RolloutTests`, `F8PlaybackMatrixTests`,
`M3uPlaylistParserTests`, provider / persistence / player tests. Full automated
suite passed in actual run; no screenshot / accessibility test.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Shared UI palette / `Stage*`, localized strings; no WPF components. | Jetpack Compose `Material3`, `Stage`, `MobileIcons`, `Squircle`, `MobileGlass`, `MobileMotion`, `AddSource*`, `PlayerScreen`, `GuideViewModel`. | WPF controls + custom `HwndHost`, `MpvHost`, code-behind. | Partially verified | No Compose APIs in Windows; no claim pixel parity. | Rendered screenshot + accessibility comparison. |
| `OwnTVIcons`; `StageGlyph`. | `MobileIcons`, `ScreenRotation`, icons. | `OwnTVIcons`, `StageGlyph`. | Partially verified | Different icon rendering. | Rendered check. |

## Known limitations

- No exhaustive XAML control / style / template inventory. No rendered WPF,
  screenshot, accessibility, keyboard, mouse, fullscreen, or visual regression
  test. No claim pixel parity. No claim every named control exists; source
  references mark verified only.
- `HeroVersions` rendered but not implemented; no `VersionCount`, `Versions`,
  `HomeHero`, `HomeVodTile`, `VodTitle` version data verified. `ToDo.md`.
- No `SeriesView`, no separate `DownloadsView` `ShellView`, no `PiP`, `Multiview`,
  `SoundOnly`, `OnNowTimeline`, `DayChips`.
- Disposal + dispatcher + error completeness not claimed; see Windows Architecture.
- No application source changes; no ADR.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named components / handlers; Partially verified for exhaustive XAML.
- `src/OwnTV.Desktop.App/Views/*.xaml`; `Views/*.xaml.cs`; `App.xaml`;
  `App.xaml.cs`; `Views/{MainWindow,PlayerView,MpvHost,GuideView,LiveView,SportsView,MoviesView,MovieDetailView,MoreView,MoreLeafView,LocalSyncView,SettingsView,DownloadsView}.*`.
- `Views/{CatalogTreeNodes,ChannelLogos,VodArtwork,HeroImageLoader,VodModels,HomeModels,GuideRowModels,SettingsCatalog,MoreLeafKind,LayoutMetrics,UpperCaseConverter}.cs`.
- `Views/{BackupPasswordWindow,BackupPreviewWindow,ChannelChoiceWindow,PairDeviceWindow,PinPrompt,SyncDevicesWindow,UpdateWindow}.*`.
- `src/OwnTV.Desktop.App/Theming/*`; `Localization/*`; `Interop/NativeMethods.cs`.
- `src/OwnTV.Desktop.App/OwnTV.Desktop.App.csproj`; `THIRD_PARTY_NOTICES.md`.
- `ToDo.md`; `docs/design/{ui-style-guide,action-sheet-style}.md`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `StagePalette`, `StageTokens`, `OwnTVPalette`, `StageGlyph`, localization.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main`, `MobileIcons`, `ScreenRotation`, `PlayerScreen`, `GuideViewModel`, `AddSourceForm`, `AddSourcePage`.

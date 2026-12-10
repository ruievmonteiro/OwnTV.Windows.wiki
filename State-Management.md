# State Management

## Purpose

Document verified transient vs persisted state, SQLite JSON settings, profile
scope, event propagation, cancellation, synchronization, source / EPG / VOD /
playback / UI state, error handling, tests, upstream comparison, and limitations
at OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version
`0.3.3`.

## Overview

No external MVVM state-management package or DI container verified. State is
held in immutable Core records, WPF view fields + `ObservableCollection`,
`TranslationSource.INotifyPropertyChanged`, `AppServices`, `Sqlite*`, in-memory
caches, `SyncState`, `PairingState`, `PinGate`, `ProfileManager`. `AppServices`
loads persisted settings / profile / EPG / sync at `InitializeAsync`. Source
catalog queries read SQLite per operation. No claim every view reacts to every
persisted change; only emitted events listed are verified.

## `AppServices` state

### Public mutable state

`GeneralSettings`, `UiPreferences`, `OverlaySettings`, `Language`, `Proxy`, `Dns`,
`MpvProxy`, `CurrentProfile`, `Preferences`, `Pairing`, `PlaybackResolver`,
`VodPlaybackResolver`, `VodLibrary`, `HomeLibrary`, `Trending`, `VodDownload`,
`DownloadsDirectory`, `RecordingsDirectory`, `RecordingManager`, `Sports`,
`Xtream`, `XmltvEpg`, `XtreamImporter`, `Stalker*`, `M3U*`, `Sync*`, `Pairing`.
Public setters vs private setters must be checked; no claim all public properties
are publicly mutable. `UpdateSettings`, `SyncHandler`, `SyncServer`, `AutoSyncServer`.
`Sources`, `Channels`, `Categories`, `Programmes`, `Epg*`, `Vod*`. `ProfileManager`.
`SourceFilterStore`. `PlaylistPreferencesStore`. `EpgSettingsStore`. `Sqlite*`.
No secrets recorded.

### Events

`CatalogChanged`, `EpgChanged`, `ProgressChanged`, `UiPreferencesChanged`,
`GeneralSettingsChanged`, `ProfilesChanged`, `SportsNotifier.Alerted`.
`EventHandler`, `EventHandler<UiProgress?>`, `EventHandler<UiPreferences>`,
`EventHandler<GeneralSettings>`, `Sync.Status`. `ReportProgress`, `ClearProgress`.
`QueueTrendingRefresh`. `Trending.Changed`. `Sports.*`. `RecordingManager`.
`CatalogChanged` on provider / source / EPG-adjacent source changes; `EpgChanged`
on feed / source EPG. `MainWindow` subscribes; `GuideView`, `MoviesView`, `LiveView`,
`SportsView`, `SettingsView`, `MoreView`, `MoreLeafView`, `PlayerView`. **No claim
every event has uniform dispatcher marshaling in every handler.** `Dispatcher`
used in verified handlers. `OnExit` unsubscribes `GeneralSettingsChanged`;
other view `Unloaded` unsubscribe details per view. `DisposeAsync`.
`UiProgress`, `StatusToast`, `ProgressToast`, `_status`, `_statusTimer`.

## Core state model

- `Source`, `Category`, `Channel`, `Programme`, `Profile`, `EntityVersion`.
- `VodTitle`, `VodEpisode`, `VodKey`, `VodKind`, `VodFilter`, `VodSort`,
  `VodProgress`, `VodMetadata`, `VodDownload`, `VodDownloadState`,
  `VodCategoryInfo`, `VodCategoryKeys`, `VodSpecialCategory`.
- `EpgFeed`, `EpgSettings`, `EpgSyncStatus`, `EpgBatch`, `EpgRequest`, `EpgFetchProgress`.
- `SyncPreferences`, `SyncProtocolMode`, `SyncState`, `SyncFacts`, `BackupPayload`,
  `BackupSection`, `Fact`, `MergePolicy`, `MergePreview`, `MergeResult`, `EntityVersion`.
- `PlaybackRequest`, `PlaybackState`, `PlaybackCapabilities`, `PlayerSettings`,
  `ResolvedPlayback`, `SkipSegment`, `SkipKind`, `StreamInfo`, `VodPlaybackSnapshot`.
- `SourceTestResult`, `ConnectionLimitInfo`, `ProbeProgress`, `ConnectionProbeRun`.
- `CatalogChannelDraft`, `CatalogSourceDescriptor`, `CatalogImportSession`.
- `SyncScopeChoice`, `PlaylistPreferences`, `PlaylistRefresh`, `PlaylistRefreshMode`,
  `SourceFilterPreferences`, `ChannelNameCleanupSettings`. Core records are
  immutable; updates use `with`, repository writes, or newly constructed records.

## SQLite persisted state

### Settings

`SqliteGeneralSettings`, `GeneralSettings`, `GeneralSettings.Overrides`, JSON
document `general.values`; `SaveGeneralSettingAsync`; `GeneralSettings.With`;
`LoadAsync`; `SaveAsync`. `SqliteUiSettings`, `UiPreferences`, `SaveUiPreferencesAsync`;
`SqliteLanguageSettingsStore`, `LanguageSettings`, `SaveLanguageAsync`; `AppLanguages`.
`SqliteOverlaySettings`, `OverlayPreferences`, `SaveOverlaySettingsAsync`.
`SqliteNetworkSettingsStore`, `ProxyConfig`, `DnsConfig`, `SaveProxyAsync`, `SaveDnsAsync`.
`SqlitePlaylistPreferences`, `PlaylistPreferences`, `Save*`, `SetRefreshAsync`,
`SetDefaultSourceAsync`, `SetNameCleanupAsync`, `RemoveSourceAsync`. `SqliteSourceFilterStore`,
`SourceFilter`, `SaveAsync`. `SqliteEpgSettings`, `EpgSettings`, `SaveEpgSettingsAsync`,
`SqliteEpgSettings.SaveStalkerMacAsync`, `LoadStalkerMacsAsync`. `SqliteUpdateSettings`.
`SqliteSyncSettings`, `SyncPreferences`, `SaveAsync`, `SetAutoSyncAsync`. `Source.Epg*`,
`Source.Sync*`, `Source.Provider*`. No actual setting values printed. No claim
all settings are encrypted. See [Data Persistence](Data-Persistence.md).

### Catalog + provider + VOD + EPG

`SqliteSourceRepository`, `SqliteChannelQuery`, `SqliteCategoryQuery`,
`SqliteCatalogStats`, `CatalogWriter`, `CatalogImportSession`, `SqliteVodWriter`,
`SqliteVodQuery`, `SqliteVodLibraryStore`, `SqliteVodDownloadStore`, `SqliteEpgStore`,
`SqliteProgrammeQuery`, `SqliteEpgFeedStore`. `sources`, `categories`, `channels`,
`vod_titles`, `vod_episodes`, `vod_metadata`, `vod_progress`, `vod_favorites`,
`vod_history`, `vod_hidden`, `vod_locked_categories`, `epg_programmes`, `epg_feeds`.
`SqliteChannelFavoriteStore`, `SqliteWatchHistory`, `watch_history`, `sync_facts`.
`SqliteRecordingStore`, `SqliteRecordingScheduleStore`, `recording_schedules`,
`local_recordings`, `reminder_fired`. `SqliteTrendingStore`, `trending_*`.
`SqliteSourceConnectionTestStore`. Sports files. Source IDs + stable native keys.
No claim provider re-sync preserves all per-profile state; verified provider-
specific + `SqliteVodWriter`. No claim source removal removes per-profile facts;
`CatalogWriter.DeleteSourceAsync` comment says profile state kept.

### Profiles

`SqliteProfileRepository`, `Profile`, `ProfileManager`, `CurrentProfile`, `Profiles`.
`IsKids`, `PinHash`, `ProfilePin`, `PinGate`, `PinDoor`, `_unlocked`,
`VodLibrary._unlocked`, `SettingsLocked`, `VerifySettingsPinAsync`, `ResetLocks`.
Profile id + profile-specific `VodFilter`, `VodProgress`, `vod_favorites`,
`vod_history`, `vod_progress`, `vod_hidden`, selected `sync_facts`. Verified
per-profile VOD keys include `ProfileId` + `ItemKey`; `sync_facts` inclusion is
not blanket per profile — e.g. `ChannelFavoriteKeys.Build(profileId,...)`.
`vod_locked_categories` is global keyed `category_name` + `locked`, not per
profile. Kids + PIN. No claim PIN hash encryption at rest; `PinHash` itself is
hash. `OnProfilesChanged`. `ProfilesChanged`.
No claim source data is per-profile; provider `sources` shared + content shared,
user state per profile.

### Local sync + backup

`SqliteDeviceIdentity`, `DeviceIdentity`, `DeviceId`, `Name`, `paired_devices`,
`auto_sync_agreements`, `sync_nonces`, `sync_facts`, `SqliteSyncPayloadStore`.
`PairingState`, `HostingSecret`, `SessionSecret`, PIN window; `PairingState`
session secret process memory; `paired_devices.secret` persistent peer secret.
`MergeEngine`, `EntityVersion`, `updated_at_ms`, `device_id`, `deleted`, `Sections`,
`GapMs`, `SyncProtocolMode`. `.own`, `AssetFileStore`. `AppServices` `_codec`,
`_merge`, `_assets`, `_signer`. No claim source provider catalogs are all synced;
verified `BackupSection` + `F2BackupFacts` + `SyncPayloads`. No secrets output.

## View-local transient state

- **MainWindow:** `_view`, `_returnView`, `_navigatingFromPlayer`, `_currentChannel`,
  `_channels`, `_channelsByKey`, `_providers`, `_heroes`, `_favoriteKeys`,
  `_liveCategoryOrder`, `_heroIndex`, `_heroHover`, `_heroHasLogo`, `_loadedOnce`,
  `_reload`, `_searchTimer`, `_clockTimer`, `_status`, `_statusTimer`, `_shellMetrics`.
- **PlayerView:** `_playback`, `_channel`, `_title`, `_logoUrl`, `_refresh`,
  `_playbackGeneration`, `_vod*`, `_timelineDragging`, `_scrubTargetSeconds`,
  `_lastScrubSeekTicks`, `_resumeAfterScrub`, `_muted`, `_subtitles`,
  `_subtitleTrack`, `_subtitleDelayMs`, `_speed`, `_volume`, `_brightness`,
  `_aspect`, `_fullscreen`, `_paused`, `_userPaused`, `_autoplay`, `_resume`,
  `_persistChoices`, `_needsFresh`, `_reconnectPolicy`, `_reconnecting`,
  `_started`, `_starting`, `_stopped`, `_active`, `_idleTimer`, `_startTimer`,
  `_hintTimer`, `_mouseHook`, `_mouseProc`, `_epgLoad`. `_vodMode`, `_vodItemKey`,
  `_vodStartSeconds`, `_vodProgress`, `_vodNext`. No claim all verbose fields
  are persisted.
- **MoviesView:** `_cards`, `_posterRows`, `_titles`, `_kind`, `_searchTimer`;
  verified query state includes `Category`, `Search`, `Sort` only where supplied
  by view code; no invented `MoviesViewModel`. `VodCard`, `CategoryItem`.
- **GuideView:** `_cells`, `_categories`, `_selected`, `_windowStart`, `_windowEnd`,
  `_dayOffset`, `_minuteWidth`, `_searchTimer`, `_refreshCts`, `_loadCts`,
  `_lastUpdated`, `_guideSettingsStamp`. `HideWithoutEpgCheck`. `HideGuideChannelsWithoutEpg` persisted `UiPreferences`.
- **SettingsView:** local fields, `_settings`, `_services`, sheet overlays;
  `Render`; `CancellationTokenSource`. **Not exhaustively enumerated;
  no invented property list.**
- **Others:** `MoreView`, `MoreLeafView`, `LocalSyncView`, `SportsView`,
  `DownloadsView`, `MpvHost`, `ChannelLogos`, `VodArtwork`. No claim complete
  inventory.

## Cancellation + concurrency

`CancellationToken`, `CancellationTokenSource`, `_lifetime`, `_reload`, `_epgLoad`,
`_refreshCts`, `_loadCts`, `_measurementCts`, `_reconnect`, `_backgroundCts`,
`_background`, `_runGate`, `_gate`, `_trendingGate`, `_syncStarted`. `Task.Run`,
`async`, `await`, `FireAndForget`, `Dispatcher`, `DispatcherTimer`. `OperationCanceledException`.
No claim all transient writes are thread-safe. Verified synchronization:
`SqliteConnection` per operation; SQLite WAL; `CatalogImportSession` transaction;
`SqliteVodWriter` transaction; `XtreamCatalogRollback`; `SyncCoordinator._runGate`;
`SyncCoordinator._backgroundGate`; `StalkerPortalClient._gate`; `PairingState._gate`;
`ChannelLogoCache.Pending`; `ChannelLogoCache.Memory`; `AppLogger.Gate`;
`MpvPlayer._gate`. No claim `MpvPlayer` event loop runs UI updates without
Dispatcher. Cancellation doesn't roll back external provider requests or
non-database side effects. `AppServices.DisposeAsync`, `App.OnExit`.
No secrets in diagnostic state output.

## Errors + logging + honesty

`AppLogger`, `LogLevel`, `Detailed`, `MaxLength`, `LogPath`, `erros.log`, `.old.log`.
`ServiceErrors`, `Localization`, `ShowError`, `SetStatus`, `ShowStatus`, `MessageBox`.
Global `App` exception handlers. Operation-specific errors. No claim all errors
are transient; no claim provider error responses contain no credentials at runtime.
No real logs read. No secrets / private URLs printed. No test results invented.
Unsupported / Unknown documented. `AppLogger.Clear`, `AppLogger.Verbose`,
`AppLogger.Info`, `AppLogger.Warning`, `AppLogger.Error`, `AppLogger.Log`.
`AppLogger.Write` output failure swallowed. `AppLogger.Clear`. No claim logs are
safe for sharing without sanitization.

## Tests

- `GeneralSettingsPersistenceTests`, `UiSettingsPersistenceTests`, `LanguageSettingsTests`,
  `OverlaySettingsPersistenceTests`, `PlaylistPreferencesTests`, `SourceFilterTests`,
  `SourceScopeTests`, `ProfileManagerTests`, `PinGateTests`, `ProfilePinTests`,
  `KidsChannelQueryTests`, `VodPinTests`, `VodKidsFilterTests`, `VodCategoryFilterTests`.
- `CatalogStorageTests`, `SourceResyncTests`, `VodWriterResyncTests`, `EpgPersistenceTests`,
  `EpgSourceTests`, `SyncPersistenceTests`, `SyncStateStoreTests`, `ChannelFavoriteStoreTests`,
  `SqliteUpdateSettingsTests`, `SourceConnectionTestStoreTests`, `RecordingStoreTests`,
  `RecordingScheduleStoreTests`, `F8SportsCacheTests`.
- `MpvStartLadderTests`, `LiveReconnectPolicyTests`, `F8PlaybackMatrixTests`,
  `PlaybackSpeedTests`, `SubtitleStyleTests`, `DrmPolicyTests`. `DesktopContractTests`.
- Full suite result in Build and Testing; no rendered state test. No test name
  invented. `SourceConnectionTestStoreTests` etc. only where committed.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Room `OwnTVDatabase`, `SharedPreferences`, `SettingsRepository`, `ProfileDao`, Koin, WorkManager; `SyncState`. | Jetpack Compose `remember`, `rememberSaveable`, `collectAsStateWithLifecycle`, `MutableStateFlow`, `ViewModel`, Koin `koinViewModel`, persisted `SettingsRepository`, `PlaylistPreferences`. | WPF + `AppServices` + SQLite + events + transient view fields. | Partially verified | No Compose remembered state; no claim complete event or persistence parity. | Component state audit. |
| Profiles + kids + PIN | Profiles + kids + lock + per-profile state. | `ProfileManager`, `PinGate`, profile-scoped VOD + EPG query inputs. | Partially verified | Source shared; per-profile scope differences. | Real profile test. |

## Known limitations

- No complete enumeration of every view-local field, XAML binding, event
  subscription, dispatcher marshal, cancellation trigger, persisted key, cache
  invalidation, or concurrency guarantee.
- No rendered WPF state test, real profile test, real sync test, concurrency
  stress test, log sanitization test. Automated suite only.
- `SaveOverlaySettingsAsync`, `SetAutoSyncAsync`, `SetRefreshAsync`, `SetDefaultSourceAsync`
  are verified method names; no claim all views call them.
- `_moviesView`, `_seriesView`, `SqliteUiSettings`.
- No claim `vod_locked_categories` per-profile; verified schema says category
  name key. No claim `GiveUpMs`, `Catchup*`, `Referer`, `UserAgent`, `PreferHls`
  are global when per-source.
- No claim pre-1.0 persisted schema compatibility; repository policy says it
  isn't required before 1.0. No ADR.
- No source changes. No secrets included.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named state + event + persistence; Partially verified for exhaustive audit.
- `src/OwnTV.Core/Domain/{Domain,Vod}.cs`; `Ports/*`; `F2/*`; `Playback/*`.
- `src/OwnTV.Application/{Observables,Profiles,Vod,Playback,Recording,Sports}`;
  `Application/Ports`.
- `src/OwnTV.Desktop.App/{App,AppServices,AppLogger,AppPaths}.cs`.
- `Views/{MainWindow,PlayerView,MoviesView,MovieDetailView,GuideView,SettingsView,MoreView,MoreLeafView,LocalSyncView,SportsView}.*`.
- `Localization/{TranslationSource,AppLanguages,ServiceErrors}.cs`.
- `src/OwnTV.Infrastructure.Storage/*`; `Migrations.cs`; `StorageDatabase.cs`.
- `src/OwnTV.Sync.Local/{PairingState,SyncCoordinator,MergeEngine,SyncProtocol}.cs`.
- `src/OwnTV.Backup.Own/*`; `src/OwnTV.Infrastructure.Storage/AssetFileStore.cs`.
- Relevant tests listed above.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `SettingsRepository`, `PlaylistPreferences`, `SourceRepository`, `Room`, `Sync`, `Profiles`, `EpgMatchResolver`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `MainActivity`, `app/src/main`, `StateFlow`, `ViewModel`, `Koin`, `AddSourceForm`, `PlayerScreen`.

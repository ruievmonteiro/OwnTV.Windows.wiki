# Background Tasks

## Purpose

Document verified in-process startup work, fire-and-forget tasks, `DispatcherTimer`,
`SyncCoordinator`, recordings, downloads, Sports, EPG / playlist refresh,
trending, cancellation, persistence, error handling, callers, tests, upstream
comparison, and limitations at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`. No recurring
provider scheduler is claimed without verified code.

## Overview

No `BackgroundService`, `IHostedService`, Android `WorkManager`, Windows Task
Scheduler registration, tray-resident process, installer scheduled task, or
separate worker process verified. Background means in-process `async`, `Task.Run`,
`_ =`, `FireAndForget`, `Task.Run`, `DispatcherTimer`, `SyncCoordinator`, and
services launched by `App.OnStartup`, `MainWindow.OnLoaded`, or explicit calls.
No claim work continues after `App.OnExit`. `AppServices.DisposeAsync`.
Startup calls aren't awaited in `App.OnStartup` for verified `_ =` calls.
Some background paths use `CancellationToken.None`, not app `_lifetime`, in
verified source; inspect caller before relying on cancellation.

## App startup work

`App.OnStartup`:

1. `RefreshDueEpgSourcesAsync` startup one-shot.
2. `RefreshDuePlaylistsAsync` startup one-shot.
3. `QueueTrendingRefresh`.
4. `StartSyncAsync`.
5. `CheckUpdatesOnStartupAsync`.
No `DispatcherTimer` created in `App` for provider refresh. `App.CheckUpdatesOnStartupAsync`
checks `UpdateDistribution.UpdatesEnabled`, `AutoCheckEnabled`, `LastCheckUtcMs`
six-hour gate; catches + logs. `UpdateDistribution.UpdatesEnabled=false`.
No claim update checks happen if user blocks startup process.

### `RefreshDuePlaylistsAsync`

Called startup. Reads `PlaylistPreferences`, `Sources`; `PlaylistRefresh`;
`PlaylistRefreshMode`. Per source `Off`, `Startup`, `Hours6`, `Hours12`, `Manual`;
`Threshold`, `ManualDays`. `PlaylistRefreshMode.Startup`, `Hours6`, `Hours12`,
`Manual`, `Off`. `Source.UpdatedAtUtc`. `ResyncSourceAsync`. `CatalogChanged`
inside called methods; no claim auto refresh `removeMissing`. `Off`. Error per
source logged; outer catch logs; no rethrow. No recurring `DispatcherTimer`.
Manual + `SyncScopeChoice` + provider-specific source `Sync*`. `CancellationToken`
from caller; app startup passes none explicitly. `PlaylistPreferences`.
No claim provider `Later` remainder tied to `RefreshDuePlaylistsAsync`; `Later`
background tasks launched at source add / re-sync calls.

### `RefreshDueEpgSourcesAsync`

Called startup. `Sources`, known kinds Xtream + Stalker, `EpgEnabled`, `EpgStatus`.
`EpgStatus.Connecting` reset `NotSynced`. `EpgLastSyncUtc`, `EpgRefreshHours`
clamp `1..720`. `RefreshEpgAsync(source.Id,now,null,ct)`. Failed per source
logged + caught. `Sources.RecordEpgSyncAsync Failed` inside `RefreshEpgAsync`.
`RefreshDueEpgFeedsAsync`, `EpgFeeds`, `LastSyncAtMs`,
`epg.feed_refresh_hours clamp 1..720`, `RefreshEpgFeedAsync`. `EpgFeed`.
No recurring scheduler. `EpgChanged`. No claim M3U `RefreshEpgAsync(sourceId)`
for M3U. `GuideView`, `SettingsView` manual. No claim EPG fetch periodic while
app runs after startup. No claim `EpgRefreshHours` uses `PlaylistRefresh`.
No claim `EpgRefreshHours` changes take effect without restart + recheck; verify.

### `QueueTrendingRefresh` + `WarmTrendingAsync`

`QueueTrendingRefresh`, `_ = WarmTrendingAsync`, `_trendingGate`. `Trending`,
`TrendingService`, `SqliteTrendingStore`, `TmdbVod`, `VodQuery`, `Sources`.
`WarmAllAsync`, `RefreshNowAsync`, `CatalogChanged`, `AppLogger`. `_trendingGate`
serializes startup + imports + calls; `Release`. Errors logged. `Trending.Changed`.
`QueueTrendingRefresh` called on source imports + verified operations. No claim
recurring `DispatcherTimer`. `ForceTrendingRefreshAsync`. `SetAutoSyncAsync`.
`MetadataSource`, `Trending.Enabled`, `MetadataSource=off`, `metadata_source`;
`metadata_language`; `VodLibrary.MetadataSource`, `HomeLibrary`. `SaveGeneralSettingAsync`.
No claim hidden `MetadataSource=off` blocks direct `QueueTrendingRefresh` call;
`Trending.Enabled` controls service. No secrets.

### `SyncCoordinator`

`AppServices.StartSyncAsync`, `_syncStarted`, `SyncServer.Start`, `AutoSyncServer`,
`DiscoveryForSync.Advertise`, `SyncHandler`, `SyncServer.Port`, `GapMs`, `Sections`.
`Preferences.Protocol`, `SyncProtocolMode.Core`, `SyncProtocolMode.Legacy`;
`SyncProtocol.CoreManualPort`, `CoreAutoSyncPort`. `SocketException` on primary
port returns early; verified comment says port conflict disables pairing;
`AutoSyncServer` `SocketException` logs / continues manual. `Preferences.AutoSyncEnabled`
→ `SyncCoordinator.StartBackgroundAsync`. `SyncCoordinator`, `_background`,
`_backgroundCts`, `_backgroundGate`, `_runGate`, `_gapMs=max(15000,gapMs)`.
No claim background loop starts when `AutoSyncEnabled=false`. `SetAutoSyncAsync`.
`SyncCoordinator.BackgroundLoopAsync` details verified source inspection partial;
no invented timer schedule except verified `_gapMs`. `SyncReport`, `SyncStatus`,
`SyncStage`. `RunOnceAsync`, `RunDeviceAsync`, `RunAsync`, `PreviewAsync`.
`StopBackgroundAsync`. `DisposeAsync`. Error per peer caught; cancellation rethrown.
No recurring provider sync.

### RecordingManager

`MainWindow.OnLoaded` `_services.RecordingManager.Start`, `ChannelLookup`, `_channelsByKey`.
`RecordingManager`, `RecordingScheduleStore`, `_recordingStore`, `RecordingEngine`,
`RecordingsDirectory`, `PlaybackResolver`, `Schedule`, `ReminderDue`, `RecordingChanged`.
`recording_schedules`, `local_recordings`, `reminder_fired`. `SqliteRecordingScheduleStore`,
`SqliteRecordingStore`. `RecordingManager.DisposeAsync`, `AppServices.DisposeAsync`.
No invented `DispatcherTimer` inside `RecordingManager`; verified `MainWindow`
uses `Dispatcher` to surface events; `RecordingManager` inspection doesn't prove
scheduler primitive. `ReminderDue`, `OnReminderDue`, `OnRecordingChanged`.
`MainWindow.OnReminderDue`, `OnRecordingChanged`. No claim scheduled capture
requires active playback; `Channel.Catchup`, `Programme.CatchupUrl`, `Schedule`
provider output separate; `RecordingEngine` checks `DrmPolicy` verified. Errors
`OnError`, `AppLogger`. `CancellationToken`. No real recording test. No secrets.

### VOD downloads

`VodDownloadService`, `VodDownload`, `SqliteVodDownloadStore`, `vod_downloads`.
`AppServices.VodDownload`, `VodDownloadService.InitializeAsync`, `DisposeAsync`.
`VodDownloadState`, `Queued`, `Downloading`, `Paused`, `Completed`, `Failed`.
`MaxConnectionsPerDownload`, `DefaultProviderCap`, `WifiOnly`, `IsMeteredConnection`,
`MeteredError`, `DownloadsDirectory`. `DownloadsView`, `MoviesView`. `Changed`.
`VodDownloadService.EnqueueAsync`. `InitializeAsync` requeues persisted `Queued`
and `Downloading`, resets `State=Queued`, `BytesDone=0`, `Error=null`,
`SpeedBytesPerSec=0`, `EtaSeconds=null`, `Connections=1`, calls `UpdateAsync`,
starts `RunAsync`. `Paused`, `Failed`, `Completed` aren't auto-resumed by
initialization. `MaxTransferAttempts=3`. No claim Wi-Fi monitoring uses OS
network event; verified `IsMeteredConnection` checks currently operational
wireless interface + `WifiOnly`; `NetworkInterface.GetAllNetworkInterfaces`.
`VodDownloadService.MeteredError`, set `DownloadErrors.Metered`. No claim
`IsMeteredConnection` checks OS metered cost. Errors + `VodDownload.Error`;
cancellation. `VodDownload` `SpeedBytesPerSec`, `EtaSeconds`, `Connections`,
`BytesDone`, `BytesTotal`. No claim real restart test run. No claim VOD
download URL `create_link` is refreshed at actual download time unless caller
resolved. `MaxTransferAttempts=3` applies only when `DownloadPolicy.IsProviderRefusal`
is true (HTTP `429` or `458`); retry delay `DownloadPolicy.BackoffSeconds`
uses `Retry-After` / `30s`, clamped `1..300`, `DownloadPolicy.SessionLimitCode=458`,
`DownloadPolicy.TooManyRequestsCode=429`. When attempts are exhausted provider-
refusal returns without `Failed` in shown code; state remains `Paused` with
`DownloadErrors.Retry`. Other failures aren't automatically retried.

### Sports + other app services

`Sports`, `SportsService`, `SportsNotifier`, `EspnSportsSource`, `FileSportsCacheStore`,
`FileSportsConfigStore`. `Sports.SetEnabled`, `InitializeAsync`, `Refresh`,
`Activate`, `SportsDemand`. `MainWindow._sportsHomeDemand`. `SportsNotifier.Alerted`, `MatchAlert`. No claim full Sports background scheduler; `RolloutFeature.F7`.
No claim Sports disabled removes cache / configuration; dev-readme says disabled
feature doesn't delete cache / config but current verified source inspected
doesn't contradict; rely on feature verification. `Profile`, `Language`. No test.
No claim `TheIntroDB`, `Tmdb`, `Espn`, `GitHubReleases` background unless
called. `TheIntroDbClient`, `TmdbVodClient`, `GitHubReleaseSource`, `UpdateDownloader`.

## Dispatcher timers

Verified `DispatcherTimer` instances (not exhaustive claim no others):

- `MainWindow._clockTimer`, `Interval=1s`, `OnClockTick`, `UpdateClock`.
- `MainWindow._searchTimer`, `Interval=300ms`, `OnSearchTimerTick`.
- `MainWindow._statusTimer`, `Interval=4s`, `OnStatusTimerTick`.
- `PlayerView._idleTimer`, `OverlayIdleDelay=4s`, `HideOverlayIfIdle`.
- `PlayerView._startTimer`, `Interval=100ms`, `TryStartPlayback`.
- `PlayerView._hintTimer`, `Interval=1.4s`, hides hint.
- `GuideView._searchTimer`, `Interval=250ms`, `OnSearchTimerTick`, `OnSearchChanged`.
- `GuideView._wheelTimer`, `Interval=16ms`, `OnWheelTick`; `_wheelHorizontal`; `_wheelTarget`, `_horizontalWheelTarget`.
- `MoviesView._searchTimer`, `_searchTimer` search delay; no claim interval
  unless read. `GuideView`, `MoviesView`. `MainWindow`, `PlayerView`.
- `AppServices`, `SettingsView` other timers; inspect actual before claiming.
`Dispatcher`, `DispatcherPriority.Render`. No claim `DispatcherTimer` runs when
app stopped. No claim rendered frame timing. No claim provider refresh.

### `FireAndForget`

`ObservableExtensions`, `FireAndForget`. `async void` event handlers;
`_ =`. Verified fire-and-forget in `App.OnStartup`, `MainWindow`, `PlayerView`
(`TryStartPlayback`, `ReconnectAsync`, `UpdateFraming`, `ApplySubtitleTimingAsync`
where shown), `AppServices` Xtream / Stalker remainder, `MoviesView`. Errors:
`FireAndForget` catches? **Not assumed.** Many verified call sites attach no
caller `await`; operation-level catches log inside called service; outer
`App.OnUnobservedTaskException` marks observed + logs; global dispatcher handler
for async-void dispatcher exceptions. No claim all errors reach `ShowError`.
No claim exceptions are swallowed silently. No claim fire-and-forget operations
can be cancelled on navigation unless explicit token. No claim `Task.Run`
avoids blocking SQLite in all cases; verified `VodLibraryService`, `MainWindow`,
`PlayerView`, `MpvPlayer` use `Task.Run`. `MpvPlayer.OpenAsync` itself runs
`Task.Run`, caller `PlayerView` awaits; no nested claim.

## Cancellation

`CancellationToken`, `CancellationTokenSource`. `_lifetime`, `_reload`, `_epgLoad`,
`_refreshCts`, `_loadCts`, `_measurementCts`, `_backgroundCts`, `_events`.
`_events` `MpvPlayer`. `ReconnectAsync` doesn't create a separate
`CancellationTokenSource`; it uses `_playbackGeneration`, `_reconnecting`, `_stopped`, `_userPaused`,
`_active`. No claim delayed reconnect `Task.Delay` takes token in `PlayerView`
shown; `await Task.Delay(decision.Delay)`; after delay rechecks. No claim
`Task.Delay` cancellation token passed. `OperationCanceledException`.
`AppServices.CancelMeasurement`, `_measurementCts.Cancel`. `Sync.StopBackgroundAsync`.
`VodDownload`, `Recording`, `Downloads`, `AppServices.DisposeAsync`. No claim
external provider request cancellation rolls back provider side effects.
No claim all startup work accepts app `_lifetime`. `CancellationToken.None`
in verified `Sync` cleanup, `MainWindow.OpenChannelAsync`, `PlayCatchupAsync`,
startup `Stalker`, Xtream remainder etc. Source-specific.
No claim cancellation on `App.OnExit` is invoked before `_services.DisposeAsync`;
`AppServices.DisposeAsync` cancels `_lifetime` + measurement. `_services.ResetLocks`.
No secrets.

## Persistence + error handling

SQLite state + settings + VOD + EPG + sync + recordings + downloads +
`SqliteTrendingStore`, `SqliteSourceRepository`. Background writes use verified
transactions in called services. No distributed transaction. Provider network
actions can't be rolled back. `AppLogger`, `OnError`, `SyncReport`.
Migration + startup errors separate. No claim logs include secrets in Wiki;
runtime logger contents aren't read. No test result invented. No app source changed.

## Tests

- `LiveReconnectPolicyTests`, `MpvStartLadderTests`, `F8PlaybackMatrixTests`,
  `SyncPersistenceTests`, `SyncStateStoreTests`, `MergeEngineTests`,
  `LocalSyncIntegrationTests`, `SyncProtocolTests`, `ProtocolFixtureTests`.
- `VodDownloadServiceTests`, `VodDownloadPersistenceTests`, `VodDownloadServiceTests`,
  `VodWriterResyncTests`, `RecordingStoreTests`, `RecordingScheduleStoreTests`,
  `F8SportsCacheTests`, `SportsF7DataTests`, `F8SportsCacheTests`.
- `EpgPersistenceTests`, `EpgSourceTests`, `EpgFeedSourceLinkTests`,
  `SourceResyncTests`, `PlaylistPreferencesTests`, `PlaylistRefresh` tests if
  committed; `M3uPhase3Tests`, `XtreamCatalogImporterTests`.
- `TrendingTests`, `VodMetadataBatchTests`, `HomeLibrary`, `TrendingService`
  tests if committed. No test name invented. No scheduler test claimed.
- Full automated suite result in Build and Testing. No rendered timer test, real
  recording, real download, real sync, real provider, real Sports test.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `CatalogSyncScheduler`, `CatalogSyncWorker`, `AutoRefresh`, `EpgSyncScheduler`, `EpgSyncWorker`, `CatalogBackfill`, `LocalAutoSyncScheduler`, `LocalAutoSyncRunner`, `LocalAutoSyncWorker`, `TrendingRefreshWorker`, `Recording*`, `VodDownload`, WorkManager. | `WorkManager`, `PlaylistRefresh`, `EpgRefresh`, `LocalAutoSync*`, `Recording`, `Downloads`, `Sports`, `Dispatcher`, `Lifecycle`, `AppForeground`. | In-process startup + `DispatcherTimer` + explicit services; `SyncCoordinator`. | Partially verified | No verified WorkManager / foreground / persistent scheduler; scheduling + restart recovery + background constraints differ. | Long-running + restart + network test. |
| Auto refresh startup + foreground. | Startup + foreground + scheduler verified in Core `AutoRefresh`. | Startup only verified in Windows `App.OnStartup`. | Verified for Windows startup; Partially verified upstream | Windows no verified recurring. | Real long-running test. |

## Known limitations

- No claim periodic provider EPG / playlist refresh, scheduled Windows task,
  persistent job queue, WorkManager, tray process, app-alive requirement check,
  recurring Sports refresh, cloud sync, or update checking while running.
- No claim all fire-and-forget operations are error-safe, cancelled on
  navigation / exit, ordered, or dispatched to UI. No claim every `async void`
  event handler has local `try` / `catch`.
- No claim restart recovery details for recordings, local sync, Sports,
  trending, provider `Later`, source caches. `Unknown` where not read.
  `VodDownloadService.InitializeAsync` restart behavior above is verified from
  source but not tested on restart.
- No claim `IsMeteredConnection` detects OS metered cost; verified checks
  operational wireless presence + `WifiOnly`. `WifiOnly`. `MeteredError`.
- No claim `RecordingManager` scheduler primitive beyond verified app calls.
- No real-device, rendered, real provider, real recording, real download, real
  sync, real scheduling, packaging test. Full automated suite only.
- No secrets / private URLs / real logs / actual schedule data reproduced.
- No ADR. No application source modified.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named startup / service / timer calls; Partially verified for full
  scheduling + restart audit.
- `App.xaml.cs`; `AppServices.cs`; `AppServices.{StartSyncAsync,RefreshDueEpgSourcesAsync,RefreshDuePlaylistsAsync,QueueTrendingRefresh,WarmTrendingAsync,ForceTrendingRefreshAsync,DisposeAsync}`.
- `Views/MainWindow.xaml.cs`; `Views/PlayerView.xaml.cs`; `Views/GuideView.xaml.cs`;
  `Views/MoviesView.xaml.cs`; `Views/DownloadsView.*`; `Views/SettingsView.*`.
- `Application/{Observables,Recording,Vod,Sports}`; `Application/Ports`.
- `src/OwnTV.Application/Vod/VodDownloadService.cs`; `VodDownloadService` methods
  read only to verified listed checks; no restart claims.
- `src/OwnTV.Application/Recording/RecordingManager.cs`; `RecordingEngine.cs`;
  `src/OwnTV.Infrastructure.Storage/SqliteRecordingStore.cs`;
  `SqliteRecordingScheduleStore.cs`; `SqliteVodDownloadStore.cs`.
- `src/OwnTV.Sync.Local/SyncCoordinator.cs`; `SyncProtocol.cs`;
  `SyncPreferences`; `SqliteSyncSettings`. `SyncState`.
- `src/OwnTV.Core/Ports/PlaylistPreferences.cs`; `Epg.cs`; `F2/EpgFeeds.cs`.
- `src/OwnTV.Core/Playback/LiveReconnectPolicy.cs`; `MpvPlayer`.
- `src/OwnTV.Desktop.App/AppLogger.cs`. Relevant tests listed above.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `CatalogSyncScheduler`, `AutoRefresh`, `EpgSyncScheduler`, `CatalogSyncWorker`, `CatalogBackfill`, `LocalAutoSync*`, `TrendingRefreshWorker`, `Recording`, `Download`, `Sports`, tests.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main`, `WorkManager`, `LocalSyncViewModel`, `LocalAutoSyncViewModel`, `EpgSourcesViewModel`, `PlayerScreen`, `README.md`.

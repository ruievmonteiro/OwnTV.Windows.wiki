# Application Architecture

## Purpose

Describe verified layering, composition, execution flow, dependencies, error
handling, cancellation, persistence, and HTTP boundaries in OwnTV.Windows at
commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

OwnTV.Windows uses a layered C#/.NET design with manual composition rather than
an external DI container.

1. **OwnTV.Core** contains domain records, ports/interfaces, pure rules, enums,
   and shared contracts. Its project description says no I/O, no UI, no platform
   dependencies.
2. **OwnTV.Application** implements application services and use-case helpers
   over Core ports; it references only OwnTV.Core.
3. **Infrastructure projects** implement persistence, catalog parsing/import,
   networking, Stalker protocol, updates, `.own` backup, local sync, and libmpv.
4. **OwnTV.Desktop.App** is the WPF executable and **composition root**. Its
   `AppServices.CreateAsync` builds concrete repositories, importers, HTTP
   clients, player support, sync services, EPG services, VOD services, and
   profile services. Views receive `AppServices`; verified comments say view
   models never construct infrastructure types and handlers are wired in
   `AppServices`, not views.
5. **Tests** exercise Core pure logic, SQLite persistence, importers, Stalker,
   backup, sync, player policy, updates, and contracts using xUnit v3.

`AppServices`, not `MainWindow`, owns provider operations. `MainWindow` owns
shell navigation and event subscriptions. `PlayerView` owns in-window playback
presentation and calls `MpvPlayer`. `SettingsView`, `MoviesView`, `LiveView`,
`GuideView`, `SportsView`, `MoreView`, `LocalSyncView`, `DownloadsView`, and
other views are presentation surfaces over `AppServices` / Core queries.

## Implementation

### Application startup

`App.OnStartup`:

1. Registers global exception handlers.
2. Creates `AppPaths.DataRoot`.
3. Constructs `StorageDatabase(AppPaths.DatabasePath)`.
4. Awaits `MigrateAsync`; migration failure logs, displays `App.DatabaseError`,
   `Shutdown(1)`, returns.
5. Awaits `AppServices.CreateAsync(database)`.
6. Applies theme and creates `MainWindow`.
7. Shows window.
8. Starts local sync without blocking catalog; port conflict disables pairing.
9. Starts one-shot due EPG refresh.
10. Starts one-shot due playlist refresh.
11. Queues trending refresh.
12. Checks updates only when `UpdateDistribution.UpdatesEnabled`,
    `UpdateSettings.AutoCheckEnabled`, and six-hour elapsed conditions permit;
    current `UpdateDistribution.UpdatesEnabled` is `false`.

CLI mode is entered when first argument starts with `--`. Verified switches:
`--protocol-probe`, `--seed-synthetic`, `--stats`, `--reimport-stalker`,
`--query-bench`. Unknown switches return `2`. CLI returns before `MainWindow`.

### AppServices initialization

`AppServices` constructor creates SQLite repositories, query services, importers,
EPG stores, VOD stores/writers, home/trending services, downloads, recordings,
sync state/payload stores, pairing, discovery, backup codec, merge engine,
assets, network-related fields, and identity-related fields. `InitializeAsync`
loads independent settings/profile/EPG/sync preferences concurrently with
`Task.WhenAll`; rebuilds network clients; applies proxy/DNS; repairs Stalker /
M3U source unification; initializes Sports; constructs Xtream, XMLTV, Xtream
importer, Stalker portal, Stalker importer, playback resolvers, VOD importers,
TMDB, VOD downloads, recordings, local sync server/coordinator. Construction
versus executed callers is distinguished; not every constructed type is proof a
feature runs.

### Catalog execution flow

```mermaid
flowchart TD
    Settings[SettingsView.AddPlaylistAsync] --> Kind{Source.Kind}
    Kind -->|xtream| XtreamReq[XtreamImportRequest]
    Kind -->|m3u| M3uReq[PlaylistImportRequest]
    Kind -->|stalker| StalkerReq[StalkerImportRequest + StalkerVod]
    XtreamReq --> Services[AppServices.ImportXtreamSourceAsync]
    M3uReq --> ServicesM3u[AppServices.ImportPlaylistAsync]
    StalkerReq --> ServicesStalker[AppServices.ImportStalkerLibraryAsync]
    Services --> XtreamImporter[XtreamCatalogImporter.ImportAsync]
    ServicesM3u --> M3uImporter[M3uPlaylistImporter.ImportAllAsync]
    ServicesStalker --> StalkerImporter[StalkerCatalogImporter.ImportAsync]
    ServicesStalker --> StalkerVod[StalkerVodImporter.ImportAsync]
    XtreamImporter --> Writer[CatalogWriter / CatalogImportSession]
    XtreamImporter --> Vod[SqliteVodWriter]
    M3uImporter --> Writer
    M3uImporter --> Vod
    StalkerImporter --> Writer
    StalkerVod --> Vod
    Writer --> DB[(SQLite sources / categories / channels)]
    Vod --> DB2[(SQLite vod_titles / vod_episodes)]
    DB --> Changed[AppServices.CatalogChanged]
    DB2 --> Changed
    Changed --> Reload[MainWindow.OnCatalogChanged / views refresh]
```

### Re-sync and delete

`AppServices.ResyncSourceAsync(sourceId, ct, removeMissing=false)` reads
`Source`, applies per-source `ChannelNameCleanupSettings`, dispatches `stalker`,
`xtream`, `m3u`, and rejects other kinds. M3U re-import accepts local or
HTTP(S) origins; `source.ImportOrigin ?? source.Url` is used. `ReplaceExisting*`
and `PruneMissing*` controls are passed according to `removeMissing`.
`CatalogChanged`, `QueueTrendingRefresh`, and EPG registration hooks run only
on verified successful paths. `DeleteSourceAsync` calls
`CatalogWriter.DeleteSourceAsync`, removes EPG feeds, playlist preferences,
source connection test state, emits catalog/EPG changes. `ClearChannelsAsync`
calls `CatalogWriter.ClearAsync`, which removes channels, categories, and sources
in one transaction while retaining settings and EPG data, then calls
`EpgFeeds.RemoveAllLinkedAsync`, removing source-linked EPG feeds and the
programmes belonging to those feeds. Manual / unlinked EPG feeds, other settings,
and per-profile data are not claimed removed; `epg_programmes` rows for removed
catalog sources are not explicitly deleted by this path and are subject to
`SqliteEpgStore` retention. `AppServices.ClearChannelsAsync` itself states the
narrower verified contract: clear local channels, categories, sources, keep
settings and manual EPG feeds.

### Query execution flow

- **Live:** `KidsChannelQuery` decorates `SqliteChannelQuery`; filters source,
  category, search, keyset cursor; applies source visibility `sync_live`,
  global category regex, profile kids restrictions; streams pages in
  `(sort_key, source_id, native_id)` order. `SqliteCategoryQuery` supplies
  categories. `CatalogText.Fold` / `CatalogText.LikePattern` normalize search.
- **Guide:** `GuideView` requests `GuideWindow`; `SqliteProgrammeQuery` selects
  overlapping cached programmes; `EpgPriority.Resolve` resolves ordered feed
  overlaps; `GuideView` builds cells / gaps and `ChannelChoiceWindow` handles
  multiple variants. `ListGuideChannelsAsync` and `ListEpgKeysAsync` use
  catalog EPG keys.
- **VOD:** `MoviesView` / `SeriesView` use `VodLibraryService.LoadPageAsync`;
  `SqliteVodQuery` applies source scope, category allowlist, kids filtering,
  hidden items, favorites/history/progress, sort, paging; `VodLibraryService`
  merges metadata and per-profile state; `VodLibraryService.ListEpisodesAsync`
  handles M3U / Stalker cached episodes, Xtream lazy episodes, `VodEpisodeMerge`,
  `EpisodeOrder`.
- **Sources:** `SqliteSourceRepository`, `SqliteCatalogStats`, `SqliteEpgFeedStore`,
  `SqlitePlaylistPreferences`, `SqliteSourceFilterStore`.
- **Profiles:** `ProfileManager`, `SqliteProfileRepository`, `PinGate`, profile
  IDs; VOD state keys are per profile; current profile changes propagate
  `ProfilesChanged` / `CatalogChanged` according to implemented callers.

### Playback execution flow

```mermaid
sequenceDiagram
    participant View as MainWindow / MoviesView
    participant Services as AppServices
    participant Resolver as IPlaybackUrlResolver / IVodPlaybackResolver
    participant PlayerView
    participant Mpv as MpvPlayer
    participant Native as MpvNative + mpv-2.dll

    View->>Services: Channel / VOD playback request
    Services->>Resolver: ResolveAsync
    Resolver-->>Services: ResolvedPlayback(Url, UserAgent, Referer)
    Services->>PlayerView: PlayAsync / PlayVodAsync
    PlayerView->>PlayerView: optional external player handoff
    PlayerView->>Mpv: ApplySettingsAsync
    PlayerView->>Mpv: OpenAsync(PlaybackRequest)
    Mpv->>Native: initialize once / load file
    Native-->>Mpv: property + event notifications
    Mpv-->>PlayerView: PlaybackState
    PlayerView-->>View: playback + EPG + progress UI
```

Provider-specific references include `stalker:{channelId}\n{cmd}` resolved by
`StalkerPlaybackUrlResolver`, `stalkervod:` resolved by `VodPlaybackUrlResolver`,
Xtream direct HTTP(S) URLs, M3U direct streams, catch-up URLs. `MpvPlayer`
applies `User-Agent`, `Referer`, proxy, speed, subtitles, skip segments,
playback settings, DRM refusal. `PlayerView` handles fullscreen, overlay,
scrubbing, reconnect, catch-up, VOD resume, EPG now/next, skip segments, external
player. `RecordingManager` / `RecordingEngine` share playback resolution for
recordings; VOD `VodDownloadService` handles offline downloads separately.

## Persistence operations

- Schema: `StorageDatabase.MigrateAsync`, `Migrations.All`, `PRAGMA user_version`;
  current highest verified version `20`.
- Catalog writes: `CatalogWriter.EnsureSourceAsync`, `EnsureSourceWithStatusAsync`,
  `BeginImportAsync`, `CatalogImportSession.Add`, `Commit`, `Dispose` rollback;
  `SqliteVodWriter.ReplaceSourceAsync`, `UpsertSourceAsync`,
  `UpsertTitleSectionAsync`, `UpsertEpisodesAsync`, `DeleteEpisodesAsync`,
  `InvalidateEpisodeCachesAsync`, `MarkEpisodesSyncedAsync`, `DeleteSourceAsync`.
  Private helpers `WriteTitlesAsync`, `WriteEpisodesAsync`, `PruneAsync`, and
  `PruneTitleSectionAsync` are called internally, not public entry points.
- Catalog reads: `SqliteChannelQuery`, `SqliteCategoryQuery`, `SqliteCatalogStats`,
  `SqliteSourceRepository`, `SqliteVodQuery`, `SqliteVodLibraryStore`.
- EPG writes/reads: `SqliteEpgStore.ApplyAsync`, `SqliteEpgFeedStore`, source
  EPG status methods, `SqliteProgrammeQuery`, `SqliteEpgSettings`.
- Settings: `SqliteGeneralSettings`, `SqliteUiSettings`, `SqlitePlaylistPreferences`,
  `SqliteSourceFilterStore`, `SqliteNetworkSettingsStore`, `SqliteEpgSettings`,
  `SqliteLanguageSettingsStore`, `SqliteOverlaySettings`, `SqliteUpdateSettings`.
- Sync: `SqliteSyncStateStore`, `SqliteSyncPayloadStore`, `SqliteDeviceIdentity`,
  `SqliteChannelFavoriteStore`, `SqliteWatchHistory`, `SqliteVodLibraryStore`,
  `SqliteVodDownloadStore`, `SqliteRecordingStore`, `SqliteRecordingScheduleStore`.
- Backup/assets: `OwnBackupPayloadCodec`, `CoreBackupJson`, `AssetFileStore`,
  `SyncPayloads.ExportAsync`, `SyncPayloads.ApplyAsync`, `MergeEngine`.
- Connection pragmas on every `StorageDatabase.OpenAsync`: `journal_mode=WAL`,
  `synchronous=NORMAL`, `foreign_keys=ON`, `busy_timeout=5000`, `temp_store=MEMORY`;
  SQLite pooling, private cache, read-write-create, default timeout `15`.

See [Data Persistence](Data-Persistence.md) and
[Database Migrations](Database-Migrations.md).

## HTTP operations

Provider calls are async and cancellation-aware. Verified clients:

- Xtream `XtreamClient`: GET `player_api.php`, Xtream API actions, stream URLs;
  optional User-Agent; `ResponseHeadersRead`; success check; `HttpRequestException`;
  tolerant JSON reading; no credential output in application documentation.
- M3U `AppServices.GetPlaylistResponseAsync` / `M3uPlaylistImporter`: GET local
  or HTTP(S) playlist; optional User-Agent; `ResponseHeadersRead`; success check.
- Stalker `StalkerPortalClient`: GET portal `/server/load.php`; handshake; token;
  MAC cookie; `Authorization: Bearer`; `Referer`; `User-Agent`; `X-User-Agent`;
  optional `do_auth`; profile; auth retry once. `StalkerVodSource` pages VOD /
  series; `StalkerEpgSource` bulk / per-channel EPG.
- XMLTV `XmltvEpgSource`: GET XML; `ResponseHeadersRead`; success check; stream
  `programme`; DTD ignore; no external XML resolver.
- EPG Xtream: `ShortEpgAsync`, `ScheduleAsync`, optional archive; Xtream `CatchupUrl`.
- Metadata / logos / sports / update helpers exist; see [HTTP Client](HTTP-Client.md),
  [Cache Management](Cache-Management.md), [Upstream References](Upstream-References.md).

Global network configuration uses `ProxyConfig`, `DnsConfig`, `NetworkClientFactory`.
Provider base URLs and credentials come from user source/settings, not hard-coded
content providers.

## Error handling

### Global

- `OnDispatcherUnhandledException`: log `e.Exception`, show `App.UnexpectedError`,
  `MessageBox`, set `e.Handled=true`.
- `OnUnhandledException`: log process exception.
- `OnUnobservedTaskException`: log, `e.SetObserved()`.
- CLI catches per-source exceptions in `--reimport-stalker`; other CLI exceptions
  are not converted into success.
- `AppLogger` itself catches output errors. Logs can contain exception text;
  this Wiki neither reads nor reproduces private logs or secrets.

### Operation-level

- `OperationCanceledException` is propagated or rethrown when caller cancellation
  applies; background startup tasks log failures where shown. Fire-and-forget
  startup tasks must inspect operation logs; success is not inferred.
- `ArgumentException`, `ArgumentNullException`, `InvalidOperationException`,
  `FormatException`, `HttpRequestException`, `JsonException`, `SqliteException`
  occur at verified boundaries; provider-specific failures are wrapped only in
  verified `AggregateException` / `InvalidOperationException` cases.
- Xtream has snapshot rollback for created or existing source; created-source
  rollback; restore + discard; `AggregateException` if rollback itself fails.
- M3U transaction rollback; failed created source best-effort delete; existing
  source not removed; original import error surfaces.
- Stalker live session rollback; source registration and VOD paths have explicit
  empty/partial behavior; failed pages / catalogues produce warnings only in
  verified Stalker VOD paths; not every failure cleans every external source row.
- Player start exceptions are logged/shown; MPV unavailable has dedicated code;
  DRM unsupported has dedicated code; no insecure in-app fallback; verified
  external-player ordering discrepancy is documented in Playback and EPG.
- Settings views commonly log and set status / show dialogs; some async event
  handlers use `FireAndForget`, whose errors must not be assumed displayed.

### Cancellation

- Public importers, EPG, playback-resolution, query, sync, download, and player
  methods accept `CancellationToken` where declared.
- `CatalogImportSession.Dispose` rolls back uncommitted transaction unless
  committed; SQLite VOD operations use transactions.
- `AppServices._lifetime`, UI `CancellationTokenSource`, `_reload`, `_epgLoad`,
  `_refreshCts`, `_loadCts`, sync cancellation, and download cancellation are
  implemented in relevant views/services.
- Some startup background calls pass `CancellationToken.None`; see
  [Background Tasks](Background-Tasks.md). Not all provider calls are cancellable
  if the callee does not expose cancellation.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows implementation | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Kotlin Core repositories / DAOs, source syncers, EPG, playback; Room; `CatalogSyncScheduler`, `AutoRefresh`; Koin on Android. | Kotlin + Compose shell; Koin; Mobile `AddSourceForm`, `AddSourcePage`, `PlayerScreen`, `GuideViewModel`; Core supplies engine. | Manual C# composition; WPF; SQLite; AppServices; provider importers; single mpv. | Partially verified | Framework and scheduling differences; Windows does not reproduce every Core path; see verified differences. | Cell-by-cell runtime comparison; verify unknown upstream behaviors. |

## Known limitations

- No separate MVVM framework or command library is verified; several views use
  code-behind event handlers and `async void`, with `FireAndForget` helpers.
- No background service equivalent to Android WorkManager is used in Windows;
  in-process startup tasks, `DispatcherTimer`, sync loop, and explicit services
  are what inspected source provides.
- No complete error-path test for every exception in every provider / view.
- No rendered WPF, real-provider, real-device, DRM, packaging, or concurrency
  stress test was run for this documentation task; automated suite result is
  recorded in [Build and Testing](Build-and-Testing.md).

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified.
- [`src/OwnTV.Core/OwnTV.Core.csproj`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/OwnTV.Core.csproj) — `Description`, shared contracts.
- [`src/OwnTV.Desktop.App/App.xaml.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/App.xaml.cs) — `OnStartup`, `OnExit`, `RunCliAsync`, exception handlers.
- [`src/OwnTV.Desktop.App/AppServices.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/AppServices.cs) — `CreateAsync`, `InitializeAsync`, `RebuildNetworkClients`, `ImportPlaylistAsync`, `ImportXtreamSourceAsync`, `ImportStalkerLibraryAsync`, `ResyncSourceAsync`, `DeleteSourceAsync`, `RefreshEpgAsync`, `RefreshDueEpgSourcesAsync`, `RefreshDuePlaylistsAsync`, `StartSyncAsync`, `DisposeAsync`.
- [`src/OwnTV.Desktop.App/Views/MainWindow.xaml.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/Views/MainWindow.xaml.cs) — `MainWindow`, `Navigate`, `OpenChannelAsync`, `OpenVodPlaybackAsync`, `OnGuideCatchup`.
- [`src/OwnTV.Desktop.App/Views/SettingsView.xaml.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/Views/SettingsView.xaml.cs) — `AddPlaylistAsync`, source forms, `UpdateSourceDetailsAsync` caller.
- [`src/OwnTV.Desktop.App/Views/PlayerView.xaml.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/Views/PlayerView.xaml.cs) — `PlayAsync`, `PlayVodAsync`, `StartPlaybackCoreAsync`, `LoadEpgAsync`, `PlayCatchupAsync`.
- [`src/OwnTV.Desktop.App/Views/MpvHost.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/Views/MpvHost.cs) — `HwndHost`, `BuildWindowCore`, `DestroyWindowCore`.
- [`src/OwnTV.Player.Mpv/MpvPlayer.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Player.Mpv/MpvPlayer.cs) — `OpenAsync`, `StopAsync`, `ApplySettingsAsync`, `SetSkipSegmentsAsync`, event loop.
- [`src/OwnTV.Infrastructure.Storage/StorageDatabase.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/StorageDatabase.cs) — `OpenAsync`, `MigrateAsync`, pragmas, transactions.
- [`src/OwnTV.Infrastructure.Storage/CatalogWriter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/CatalogWriter.cs) — `EnsureSourceAsync`, `BeginImportAsync`, `DeleteSourceAsync`.
- [`src/OwnTV.Infrastructure.Catalog/XtreamCatalogImporter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/XtreamCatalogImporter.cs)
- [`src/OwnTV.Infrastructure.Catalog/M3uPlaylistImporter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/M3uPlaylistImporter.cs)
- [`src/OwnTV.Infrastructure.Catalog/StalkerCatalogImporter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/StalkerCatalogImporter.cs)
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/java/tv/own/owntv/core/sync`, `core/src/main/java/tv/own/owntv/core/repository`, `CatalogSyncScheduler`, `AutoRefresh`, `XtreamSyncer`, `M3uSyncer`, `StalkerSyncer`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main/java/...`, `AddSourcePage`, `AddSourceForm`, `PlayerScreen`, `GuideViewModel`, `settings.gradle.kts`, `gradle/libs.versions.toml`.

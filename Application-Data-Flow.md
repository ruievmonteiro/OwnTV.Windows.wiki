# Application Data Flow

## Purpose

Trace verified data movement for source import, re-sync, catalog query, EPG,
playback, VOD, local sync, backup, and settings in OwnTV.Windows at commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

Primary flow: **provider / local file → provider client or parser → normalized
Core records → `CatalogWriter` / `SqliteVodWriter` / `SqliteEpgStore` → SQLite
→ Core query ports → `AppServices` → WPF views → `MpvPlayer`.** Re-sync uses
same source identity and update/prune rules; provider content is not streamed
directly to mpv on initial catalog import. Playback receives a resolved URL
separately.

No path claims full parity; verified differences are in
[Known Differences](Known-Differences.md).

## Source import flow

```mermaid
flowchart TD
    User[User chooses Xtream / M3U / Stalker] --> Form[SettingsView.AddPlaylistAsync]
    Form --> Kind{kind}
    Kind --> X[XtreamClient requests]
    Kind --> M[M3U stream parser]
    Kind --> S[Stalker portal requests]
    X --> Xtream[XtreamCatalogImporter]
    M --> M3u[M3uPlaylistImporter + M3uVodCollector]
    S --> Stalker[StalkerCatalogImporter + StalkerVodImporter]
    Xtream --> Channels[CatalogChannelDraft]
    M3u --> Channels
    Stalker --> Channels
    Channels --> CW[CatalogWriter + CatalogImportSession]
    Xtream --> Vod[VodTitle + VodEpisode]
    M3u --> Vod
    Stalker --> Vod
    Vod --> SVW[SqliteVodWriter]
    CW --> Source[sources / categories / channels]
    SVW --> VodDb[vod_titles / vod_episodes]
    Source --> Events[CatalogChanged]
    VodDb --> Events
    Events --> Views[MainWindow + MoviesView + GuideView refresh]
```

### Field transformations verified

- M3U `M3uEntry`: `tvg-id`, `tvg-name`, `tvg-logo`, `group-title`, `type`,
  `tvg-type`, `catchup`, `catchup-source`, `catchup-days`, `catchup-correction`
  / `catchup-correction-min`, `epg-channel-id`, `direct-source`, Kodi DRM
  `license_type` scheme; display name fallback; `EXTGRP`; `EXTM3U url-tvg` /
  `x-tvg-url`. Unknown directives and orphan URLs are skipped.
- M3U `BuildNativeId`: URL SHA256 first 8 bytes as lowercase hex; native id is
  URL-hash or `tvg-id#hash`. Category `Sem categoria` fallback occurs in
  `CatalogImportSession.ResolveCategory` when name is blank. Source kind `m3u`.
- Xtream live native id `{epg-key}#xtream:{stream-id}`; `epg-key` is trimmed
  `EpgChannelId` or trimmed name; category map; `XtreamUrl.Live`; `PreferHls`
  chooses `.m3u8` vs `.ts`; `Catchup`, `CatchupDays`, `CatchupType=xtream`,
  `EpgChannelId`, `DirectSource`, sort key.
- Xtream movie native id `movie:{stream-id}`; series native id `series:{series-id}`;
  `XtreamUrl.Movie`; `XtreamUrl.Episode`; category fallback `Movies` / `Series`;
  artwork, year, rating, added timestamps, plot; series episodes are not fetched
  during initial series sync. Movie `ContainerExtension` defaults inside
  `XtreamUrl.Movie` when null.
- Stalker channel native id `{epg-key}#{sha256(portal-url\nchannel-id)[0..8]}`;
  stable stream value `stalker:{id}\n{cmd}`; relative logo resolution; category;
  `IsRadio` currently supplied `false` by `StalkerChannelParser`; channel order.
  VOD title / episode records come from `StalkerVodSource`, source key rewritten
  to catalog source ID; episodes are lazy.
- `ChannelNameCleanup` can transform display name but native ID remains based on
  provider raw identity in live M3U; `CatalogImportSession.Add` applies cleanup.
- `CatalogSourceDescriptor` stores kind, URL, import origin, username, password,
  User-Agent, Referer, provider flags, catch-up settings, sync scope when
  implemented. `CatalogWriter.UniqueNameAsync` suffixes duplicate display names;
  source identity matching uses verified kind / URL / username / name rules.
- Source `UpdatedAtUtc`, `ImportOrigin`, `Epg*`, provider, `Catchup*`, `Sync*`
  fields persist. Source `Kind` is `m3u`, `xtream`, `stalker`.

## Re-sync flow

```mermaid
flowchart TD
    Request[ResyncSourceAsync sourceId removeMissing=false] --> Source[Read Source + NameCleanup]
    Source --> Kind{Kind}
    Kind --> Xtream[XtreamCatalogImporter.ImportAsync]
    Kind --> M3u[M3U local / HTTP re-import]
    Kind --> Stalker[Stalker live + VOD re-import]
    Xtream --> Scope[SyncLive / SyncMovies / SyncSeries honored on source]
    M3u --> Incoming[Full source parse]
    Stalker --> Incoming
    Scope --> Upsert[Upsert + optional prune]
    Incoming --> Upsert
    Upsert --> Stable[Stable native IDs; per-profile state retained where implemented]
    Stable --> Epg[RegisterEpgFeedsAsync where verified]
    Stable --> Changed[CatalogChanged + QueueTrendingRefresh]
```

Verified `removeMissing=true` maps to `ReplaceExisting`, `PruneMissingVod`,
`PruneMissing`, `PruneTitleSection`, `PruneAsync`, `PruneLiveAsync`, or
`prune` according provider. `removeMissing=false` does not request stale
removal. Some sources cannot prune safely when incoming set is empty or
incomplete; provider-specific behavior applies. `SyncScopeChoice.Now` / `Later`
/ `Off`, `sync_live`, `sync_movies`, `sync_series`, `SyncRemainderAsync`, and
`SyncStalkerSourceScopeAsync` implement per-section selection. Source re-sync
does not reset explicitly saved scope; tests cover this.

## Catalog query flow

```mermaid
sequenceDiagram
    participant View
    participant Services as AppServices
    participant Query as Sqlite*Query
    participant DB as SQLite
    View->>Services: request
    Services->>Query: filter + page + profile
    Query->>Query: CategoryVisibility / VodCategoryVisibility / KidsChannelQuery
    Query->>DB: parameterized SELECT
    DB-->>Query: rows
    Query->>Query: shape records / EpgPriority / EpisodeOrder
    Query-->>Services: Core records
    Services-->>View: render
```

### Live filters

`ChannelFilter.SourceId`, `CategoryId`, `Search`, `PageSize`, `AfterKey`;
`sort_key`, `name_search`, `source_id`, `native_id`, `deleted=0`, `sync_live`;
`CatalogText.LikePattern`. `CategoryVisibility` reads `sources.categoryRegex`
and `sources.showHiddenCategories`; invalid / empty regex means no regex
exclusion; excluded IDs applied before pagination. `CategoryNameFilter`. Kids
profile adds `AdultCategoryClassifier`. `CatalogCounts`, `SourceCounts`.
No catalog row is deleted merely because a category regex or hidden view filter
excludes it; verified filters are query-time.

### VOD filters

`VodFilter.Kind`, `Category`, `Search`, `VodSort`, `ProfileId`, `Offset`,
`Limit`, `UnlockedCategories`, `KidsOnly`; `VodCategoryKeys.All`, `Favorites`,
`History`, `VodSpecialCategory`; `vod_hidden`, `vod_favorites`, `vod_history`,
`vod_progress`, `vod_locked_categories`, `VodCategoryVisibility`, `PinGate`;
`sync_movies`, `sync_series`, source ID; `VodMetadata`; `VodSort.Provider`,
`Name`, `Rating`, `Added`. Paging `DefaultPageSize`, `PageSize`, `Limit`,
`Offset`, full filtered `Total`. No hidden row is permanently removed.

## EPG flow

```mermaid
flowchart TD
    Source[Xtream / Stalker source] --> Fetch[Fetch schedule + programme data]
    Feed[Standalone XMLTV EpgFeed] --> Xmltv[XmltvEpgSource.FetchAsync]
    Fetch --> Programme[Programme records]
    Xmltv --> Programme
    Programme --> Apply[SqliteEpgStore.ApplyAsync per epg_source_id]
    Apply --> Cache[(epg_programmes)]
    Cache --> Query[SqliteProgrammeQuery.StreamAsync / ListAsync]
    Query --> Priority[EpgPriority.Resolve]
    Priority --> Guide[GuideView cells + details]
    Cache --> NowNext[PlayerView now / next + progress]
    Cache --> Catchup[CatchupUrl / CatchupResolver]
    Catchup --> Player[PlayerView catch-up / Guide catch-up]
```

- Programme `ChannelKey`, `StartUtc`, `EndUtc`, `Title`, `Description`,
  `CatchupUrl`, `SourceId`; timestamps are UTC; channel key lowercased for
  standalone XMLTV. Xtream keys come from `EpgChannelId` / name + `#xtream`.
  Stalker keys are XMLTV ID / portal channel ID mapped to catalog EPG key;
  `ChannelMap` `tvg-id=stalkerChannelId`.
- `EpgBatch.FetchedAtUtc`; upsert `(channel_key,start_ms)`; newest `fetched_at_ms`
  wins; end / title / description / catchup / provenance updated; overlap
  retention `EpgPriority`; retention removes ended programmes older than seven
  days on `ApplyAsync`; `epg.lastUpdatedMs`.
- Per-source `EpgEnabled`, `EpgRefreshHours`, `EpgUseLogos`, `EpgLastSyncUtc`,
  `EpgStatus`, `EpgChannels`, `EpgProgrammes`; standalone `EpgFeed.Id`, `Name`,
  `Url`, `UserAgent`, `LastSyncAtMs`, `LastError`, `SourceId`; persisted
  `epg_feeds.sort_order`; no `EpgFeed.SortOrder`.
- `RefreshEpgAsync` sends `GuideWindow`, `fromUtc`, `toUtc`; `PeriodsFor`;
  `EpgFetchProgress`. `RefreshEpgFeedAsync` source id for XMLTV is `feed.Id`.
- `GuideView` day offset `-7..14`, 30-minute slots in grid rendering, category /
  search, hide-without-EPG, details; `GuideWindow`; cached `Programme.CatchupUrl`.
- `CatchupResolver.Resolve`; `CatchupUrl.ForM3u`; `CatchupUrl.ForXtream`;
  `CatchupUrl.TimeshiftPhpAlternate`; `XtreamUrl.Timeshift`; source `CatchupDays`,
  `CatchupPreferHls`, `ServerTimeZone`, `CatchupCorrectionMin`, `CatchupType`,
  `CatchupSource`, `Channel.CatchupDays`. `PlayCatchupAsync`, `StepTimeshiftAsync`,
  `CatchupJumps`, `GoLiveAsync`, `OnGuideCatchup`.

## Playback data flow

### Live

`Channel` + category → `IPlaybackUrlResolver.ResolveAsync` → `ResolvedPlayback`
→ `PlayerView.PlayAsync` → `PlaybackRequest` → `MpvPlayer`. `Channel.StreamUrl`
plain URLs pass through; `stalker:` references resolved per source portal;
DRM scheme `Channel.DrmScheme` passed; per-programme catch-up uses separate
`ResolvedPlayback`. `RecordWatchAsync`, `ChannelFavorites`, `watch_history`,
profile id, `ChannelId`. EPG now/next loaded for `ChannelKey`. `PlayerView`
supports pause, seek, speed, volume, mute, subtitles, skip, fullscreen, reconnect,
favorite, next/previous, catch-up, external player. `MpvPlayer` emits
`PlaybackState` including `Position`, `Duration`, `Width`, `Height`, `Error`,
`EndReached`, `Engine`, `Speed`, `StartRung`, `BufferInfo`, `Info`, `IsPlaying`,
`IsPaused`.

### VOD

`VodTitle` / `VodEpisode` + `VodKey` + `VodKind` → `IVodPlaybackResolver` /
`IPlaybackUrlResolver` equivalent for VOD `VodPlaybackUrlResolver` →
`PlayerView.PlayVodAsync`. `VodPlaybackSnapshot.PositionMs`, `DurationMs`,
`EndReached`; `vod_progress`, `vod_history`, `vod_favorites`, per profile;
`VodProgress.ItemKey`, `VodKey.Value`, `VodEpisode.NativeId`, `SeasonNumber`,
`EpisodeNumber`, `EpisodeOrder`; `VodMetadata`. Series episodes merge /
invalidate / lazy-load; `VodEpisodeMerge`. `VodDownloadService`, `VodDownload`,
`vod_downloads`, separate offline copies; no claim offline downloads share
provider URL resolution at playback.

## Local sync flow

```mermaid
sequenceDiagram
    participant Peer as Paired OwnTV peer
    participant Server as LocalSyncServer + SyncEndpointHandler
    participant Sync as SyncCoordinator
    participant Payloads as SqliteSyncPayloadStore
    participant Merge as MergeEngine
    participant Backup as OwnBackupPayloadCodec
    Peer->>Server: discovery + pairing + signed requests
    Server->>Payloads: read / apply replicated facts
    Sync->>Payloads: export local BackupPayload
    Sync->>Peer: export + import merged container
    Peer-->>Sync: remote BackupPayload
    Sync->>Merge: MergeInput(local, remote, allowed sections, timestamp, policy)
    Merge-->>Sync: merged facts + conflicts + changes
    Sync->>Payloads: ApplyAsync merged
    Sync->>Backup: encode merged payload
    Sync->>Peer: send merged payload
```

- `Fact`, `EntityVersion`, `SectionData`, `BackupPayload`, `BackupSection`,
  `MergePolicy`, `MergePreview`, `SyncPreviewReport`, `SyncReport`, `SyncStatus`;
  `updated_at_ms`, `device_id`, `deleted`; tombstones; nonces; HMAC; session
  secret; `paired_devices`; `auto_sync_agreements`; `sync_facts`.
- `F2BackupFacts` adds verified Xtream source / EPG feed / proxy / DNS facts;
  `SportsBackupFacts`, `CaptureF2SnapshotAsync`, `PersistF2FactsAsync`.
- Catalog channels / VOD provider content synchronization across providers is
  not inferred from local-sync facts; local sync replicates verified backup
  facts, not a separate channel stream in `SyncCoordinator` shown above.

## Backup flow

`ExportBackupAsync` → `PersistF2FactsAsync` → `SyncPayloads.ExportAsync` →
optional section filter → `AssetFileStore.LoadAsync` → `.own` `WriteAsync`.
`ImportBackupAsync` → `Probe` / `OpenBackupAsync` → `ReadAsync` → local export
→ `MergeEngine.Merge` → `ApplyAsync` → `ApplyF2FactsAsync` →
`ApplySportsFactsAsync` → `AssetFileStore.ApplyAsync`. `.own` encryption
password optional / probed; backup schema version; `CoreBackupJson` OwnTV_Core
`backup.json` schema v28 conversion according source; no claim pre-1.0 data
compatibility.

## Settings / profile flow

`GeneralSettings` JSON overrides under `general.values`; `UiPreferences`;
`LanguageSettings`; `OverlayPreferences`; `PlaylistPreferences`;
`SourceFilterPreferences`; `EpgSettings`; `NetworkSettings`; `Profile`;
`ProfileManager`; PIN hash; kids; current profile; per-source provider config.
`SaveGeneralSettingAsync`, `SaveUiPreferencesAsync`, `SaveLanguageAsync`,
`SaveProxyAsync`, `SaveDnsAsync`, `SaveEpgSettingsAsync`, `UpdateSourceDetailsAsync`.
`AppServices.GeneralSettingsChanged` propagates; `UiThemeService.Apply`;
`TranslationSource.SetCulture`. No secret value is recorded in this Wiki.

## Error handling

- Provider read errors happen before or during transformation; transactions
  prevent partial commits in verified import sessions; provider-specific
  rollback / warnings apply. No assumption that network side effects can roll
  back.
- Query-time regex exclusions are reversible. Prune happens only on explicit
  `removeMissing` / `Prune*`, verified incoming completeness and shrink
  protections; no prune is inferred from filters.
- EPG failures mark source / feed error where implemented; last good cached
  programmes are not explicitly claimed retained unless verified; retention
  eventually removes ended programmes.
- Playback errors do not mutate catalog source content; stream resolution
  failures surface; VOD progress only updates from verified playback callbacks.
- Cancellation token propagation follows each API; cancellation is not success.

## Known limitations

- Full provider-to-provider parity not verified; provider-specific shapes vary.
- No real provider payload capture beyond committed test fixtures; no rendered
  UI or live playback test.
- Upstream local-sync details not exhaustively compared beyond inspected
  `SyncProtocol`, `SyncEndpointHandler`, `MergeEngine`, `CoreProtocolTests`,
  `ProtocolFixtureTests`, `MergeEngineTests`, `LocalSyncIntegrationTests`.
- Backup compatibility before 1.0 is not a requirement per repository
  instructions; actual `CoreBackupJson` conversion claims are source-level.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for traced paths; Partially verified for complete caller closure.
- `src/OwnTV.Core/Domain/Domain.cs`, `src/OwnTV.Core/Domain/Vod.cs`,
  `src/OwnTV.Core/Ports/{IPlaylistImporter,Queries,Repositories,Epg,VodPorts,ChannelFavorites}.cs`,
  `src/OwnTV.Core/F2/{Xtream,EpgFeeds,CatchupResolver,Ports}.cs`.
- `src/OwnTV.Infrastructure.Catalog/{M3uPlaylistParser,M3uPlaylistImporter,M3uVodCollector,XtreamCatalogImporter,XtreamClient,StalkerCatalogImporter,StalkerVodImporter,XmltvEpgSource}.cs`.
- `src/OwnTV.Infrastructure.Stalker/{StalkerPortalClient,StalkerPortalSource,StalkerVodSource,StalkerEpgSource,StalkerChannelParser,StalkerVodParser}.cs`.
- `src/OwnTV.Infrastructure.Storage/{CatalogWriter,CatalogImportSession,SqliteChannelQuery,SqliteCategoryQuery,SqliteVodQuery,SqliteVodWriter,SqliteEpgStore,SqliteProgrammeQuery,SqliteEpgFeedStore,SqliteSyncPayloadStore,SqliteVodLibraryStore,SqliteWatchHistory}.cs`.
- `src/OwnTV.Application/{Profiles,Vod,Playback,Recording}`; `src/OwnTV.Desktop.App/AppServices.cs`;
  `src/OwnTV.Desktop.App/Views/{SettingsView,MainWindow,PlayerView,GuideView,MoviesView,MoreView}.xaml.cs`.
- `src/OwnTV.Sync.Local/{SyncCoordinator,SyncEndpointHandler,MergeEngine,SyncProtocol,HmacRequestSigner}.cs`;
  `src/OwnTV.Backup.Own/{OwnBackupPayloadCodec,CoreBackupJson,AssetPaths}.cs`.
- Relevant tests listed in [Repository Structure](Repository-Structure.md),
  especially `XtreamCatalogImporterTests`, `XtreamCatalogParserTests`,
  `M3uPlaylistParserTests`, `M3uPhase3Tests`, `M3uVodTests`,
  `StalkerCatalogImporterTests`, `StalkerPortalSourceTests`, `StalkerEpgTests`,
  `StalkerVodTests`, `EpgPersistenceTests`, `EpgSourceTests`,
  `SourceResyncTests`, `SourceScopeTests`, `VodWriterResyncTests`,
  `PlaylistEditAndPruneTests`, `VodLibraryLazyEpisodesTests`,
  `VodDownloadServiceTests`, `MergeEngineTests`, `LocalSyncIntegrationTests`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`.

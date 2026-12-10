# Cache Management

## Purpose

Document verified in-memory, SQLite, disk, provider-EPG, artwork/logo, VOD,
Sports, trending, sync, and backup caches; retention, invalidation, refresh,
failure handling, persistence, and tests at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

OwnTV.Windows uses caches to avoid repeated provider / network work, but no
cache presence proves stream availability. Source catalog itself is persistent,
not merely a cache. Query-time hidden / regex / kids / source-scope filters do
not delete provider rows. No universal cache TTL or cache encryption is claimed.

## Verified caches

| Cache | Backing / location | Retention / invalidation | Error handling |
|---|---|---|---|
| SQLite catalog | `sources`, `categories`, `channels`, `vod_titles`, `vod_episodes`, `owntv.db` | Re-import upsert; optional `removeMissing` prune; source delete; verified shrink / empty protections; `CatalogChanged`. | Transaction rollback; provider-specific partial / warnings; query-time filters reversible. |
| EPG programme cache | `epg_programmes`; `fetched_at_ms`, `epg_source_id`, `catchup_url`, `epg.lastUpdatedMs`. | Upsert `(channel_key,start_ms)`; newest `fetched_at_ms`; `end_ms` retention removes ended rows older than seven days on `ApplyAsync`. Feed URL change `RemoveProgrammesAsync`. Feed removal; source removal; feed priority. | `EpgStatus`, `LastError`, source `EpgLastSyncUtc`, `EpgChannels`, `EpgProgrammes`; `MarkError`; rethrow where implemented; no assumption stale cache retained after retention. |
| Xtream EPG cache | Programme cache `epg_source_id=Source.Id`; `ArchiveGuidePlan`; `epg.archive.{sourceId}` last-try key; separate synthetic `ArchiveGuidePlan.StoreId`. | `ShortEpg` refreshed; `ScheduleAsync` archive attempted at most according `ArchiveGuidePlan.Due` six hours (`RefetchMs`); `RetryMs` thirty minutes after verified failure; `FailedAt`; archive window; `ToStore` fills only gaps; `RetentionMs`. | Archive schedule failures logged + retry timestamp; don't fail live EPG archive? verified inner catch; source EPG failure marked by outer handler. |
| Xtream series episode cache | `vod_episodes`; `vod_titles.episodes_synced_at`. | `VodEpisodeMerge.ShouldRefreshEpisodes`, `Plan`, `InvalidateEpisodeCachesAsync`, `MarkEpisodesSyncedAsync`; cached episodes returned if refresh fails and cache exists; incoming empty returns cached; series re-import invalidates. | `OperationCanceledException` rethrown; other fetch errors return cached if `hasCache`, else throw; verified. |
| Stalker VOD / series cache | `vod_titles`, `vod_episodes`, source `stalker`; `s:` series keys. | `ListEpisodesAsync` returns cached if non-empty; `s:` fetch on demand only when cache empty; `UpsertEpisodesAsync`; no initial full episode sync; optional prune when requested. | Failed optional `get_series_info` type attempts; returns empty / cached according verified `StalkerVodSource` + `VodLibraryService`; warnings. |
| M3U cache | `m3u` source + live / VOD rows; `ImportOrigin`; `PlaylistImportResult`; `M3uVodCollector`. | Re-import; `ReplaceExistingChannels`, `PruneMissingVod`; `ReplaceExisting`, `PruneMissing`; stable URL / hash IDs; source re-sync. | Failed created source removal; existing source preserved; failed pages not inferred; empty live-only playlist does not prune VOD. |
| VOD metadata cache | `vod_metadata`, `VodMetadata`, `TmdbVodClient`, `HomeLibraryService`, `VodLibraryService`. | `metadata_source` `provider`, `off`, `tmdb`; `MetadataSource`; `VodMetadata.FetchedAtMs`; `FindAsync`; `ListMetadataAsync`; title art backfill; `metadata_language`. | Failed optional metadata lookup does not stop playback in verified skip/metadata paths; no claim all provider artwork survives prune. |
| Trending cache | `trending_snapshots`, `trending_items`, `TrendingService`, `SqliteTrendingStore`. | `next_refresh_at_ms`, `refreshed_at_ms`, `candidate_fetched_at_ms`; `WarmAllAsync`, `RefreshNowAsync`, `QueueTrendingRefresh`; per-source; `_trendingGate`. | `OnError` logs; failures don't imply cache clear; no claim external API availability. |
| Live channel logo cache | `AppPaths.LogosRoot`; `ChannelLogoCache`; disk `.img`; in-memory `Memory`; `Pending`; `Failures`. | Per-URL `LogoIdentity.CacheKey`; disk reuse; max `2_000_000` bytes; `FailureTtl=1h`; `DecodePixelWidth=256`; monogram fallback; atomic temp + move on newly downloaded image; `max_connections_per_server=4`; timeout `6s`. | Invalid scheme, non-success, too-large, empty / non-image, offline / certificate / bad payload → monogram + failure timestamp; no claim bad cached disk file is revalidated. `ChannelLogoFallback`. |
| Hero / VOD artwork cache | `AppPaths.ArtworkRoot`, `VodArtwork`, `HeroImageLoader`, provider `PosterUrl`, `BackdropUrl`, `StillUrl`, TMDB `TitleArtUrl`, `LogoUrl`. | Request replacement; no claim separate TTL; disk-backed details **Partially verified** unless `VodArtwork` implementation verified for exact cache key / retention. | Missing/invalid image falls back gradient / monogram / placeholder according caller; optional TMDB logo failure no stream impact. |
| `.own` backup asset cache | `AppPaths.AssetsRoot`; `AssetFileStore`; `AssetPaths`. | `.own` backup reads/writes assets; `LoadAsync`; `ApplyAsync`; safe relative name; source filter `.own`. | Invalid path `InvalidDataException`; `AssetPaths.Validate`; original error surface; path traversal rejected; write failure not silently treated success. |
| Sports cache | `FileSportsCacheStore`; `FileSportsConfigStore`; `AppPaths.DataRoot`; Sports SQLite? no separate SQLite tables for Sports in `Migrations`. | `Sports.SetEnabled`, `InitializeAsync`, `Refresh`; per-profile configs; cache retention not fully read; **Partially verified**. | Source says independent cache/config not deleted when feature disabled in dev-readme; verify before relying. |
| Local sync replay / merge cache | `sync_nonces`, `sync_facts`, `paired_devices`, `auto_sync_agreements`, `SqliteSyncStateStore`, `PairingState`. | Nonce replay protection; tombstones `EntityVersion.Deleted`; version `UpdatedAtUtcMs`; `DeviceId`; `GapMs`; `Sections`. | HMAC auth failure, nonce rejection, version incompatibility, per-peer errors; no claim provider caches are synced. |
| `HttpClient` caches | `SocketsHttpHandler.PooledConnectionLifetime=5m`; automatic decompression; `BoundedDns` last-good + in-flight + timeout. | Connection pooling; custom DNS `BoundedDns` stale answer when custom server times out / returns empty if last good; `FailureTtl` for logos separate. | Failed custom DNS falls back platform; `OperationCanceledException` caller cancellation rethrown; no response-body cache in `NetworkClientFactory`. |
| WPF in-memory caches | `ChannelLogoFallback.Cache`, `ChannelLogos`, `_channels`, `_channelsByKey`, `_cards`, `_posterRows`, `_titles`, `_heroes`, `GuideCell`, `MainWindow._favoriteKeys`, `VodLibraryService._unlocked`. | Refresh events; profile / category / source changes; view reload; `CatalogChanged`; `EpgChanged`. | Views handle exception + status; no claim all in-memory caches invalidate perfectly. |

## Refresh flows

### Startup and manual

- `App.OnStartup` one-shot `RefreshDueEpgSourcesAsync`, `RefreshDuePlaylistsAsync`,
  `QueueTrendingRefresh`, `StartSyncAsync`, updates.
- `PlaylistPreferences.RefreshFor`, `PlaylistRefreshMode.Off`, `Startup`, `Hours6`,
  `Hours12`, `Manual`, `PlaylistRefresh.Parse`, `Serialize`, `Threshold`,
  `MinManualDays`, `MaxManualDays`, `DefaultManualDays`. Windows due checks are
  startup-only in inspected app; no recurring playlist timer verified.
- `PlaylistRefreshMode.Manual` uses `PlaylistRefresh.ManualDays` threshold at
  startup when set; it does not itself create a recurring Windows timer.
- `Source.UpdatedAtUtc` used for playlist due check; `EpgLastSyncUtc` for EPG;
  `EpgFeed.LastSyncAtMs`; `GeneralSettings epg.feed_refresh_hours`.
- `SyncCoordinator.StartBackgroundAsync`, `StopBackgroundAsync`, `GapMs` minimum
  `15_000` in constructor; separate local sync from provider auto-refresh.

### Invalidation

- `CatalogWriter` replace / upsert; `CatalogChanged`; `EpgChanged`;
  `Sources.UpdateEpgLogosAsync`; `SqliteProgrammeQuery` always reads current DB.
- `SqliteEpgStore` `fetched_at_ms` prevents older batch overwriting newer
  programme version. Source `RecordEpgSync` retains prior last sync when
  `syncedAt=null`.
- `SqliteVodWriter.UpsertTitleSectionAsync`, `UpsertSourceAsync`, `Prune*`;
  `VodEpisodeMerge`; `EpisodeOrder`.
- `SourceFilterStore.SaveAsync`, `SourceFilterPreferences`, `CategoryVisibility`,
  `VodCategoryVisibility`, `VodCategoryFilter`, `VodHidden`, `VodLockedCategories`.
- `AppServices.UpdateEpgFeedAsync` removes programmes when URL changes.
- `AppServices.ClearChannelsAsync`, `DeleteSourceAsync`, `CatalogWriter.DeleteSourceAsync`.

## Persistence

SQLite `Microsoft.Data.Sqlite`; WAL; SQLite page cache `Private` is per
connection, not a verified shared application cache. `CacheManagement` does not
invent `cache-management` table. Application `SqliteVodLibraryStore` metadata
and `SqliteEpgStore` details in [Data Persistence](Data-Persistence.md).
File caches are outside SQLite and not automatically removed by source re-sync
unless verified.

## Error handling

No unsupported cache operation is described. Network failures affect only
caches with explicit fallback; no claim provider data will remain after
`SqliteEpgStore` retention, `Prune*`, source delete, or URL change. Logging
occurs in `AppLogger`; no private cache contents are reproduced.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `EpgRepository`, `EpgCacheFiles`, `SyncSupport`, `CatalogBackfill`, trending caches, logo caches; Android scheduler. | Mobile consumes Core caches; no separate Mobile cache implementation. | SQLite + `ChannelLogoCache`, `VodArtwork`, `AssetFileStore`, Sports files; startup refresh. | Partially verified | TTL, retention, invalidation and file formats differ; no exhaustive upstream diff. | Inspect specific cache class before migration / parity claim. |

## Known limitations

- `VodArtwork`, full `HeroImageLoader`, full `Sports` cache retention, and full
  `SqliteVodLibraryStore` cache TTL were not exhaustively read; marked Partially
  verified rather than inventing TTL.
- No cache purge tool / disk size limit / encrypted cache is claimed.
- No real provider cache run, rendered image run, offline run, or cache pressure
  test was performed; automated relevant tests are listed in
  [Build and Testing](Build-and-Testing.md).
- No private cache files were inspected.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for listed caches; Partially verified for unread retention details.
- `src/OwnTV.Infrastructure.Storage/SqliteEpgStore.cs`; `SqliteProgrammeQuery.cs`;
  `SqliteEpgFeedStore.cs`; `SqliteVodWriter.cs`; `SqliteVodQuery.cs`;
  `SqliteVodLibraryStore.cs`; `SqliteTrendingStore.cs`; `CatalogWriter.cs`;
  `CatalogImportSession.cs`; `AssetFileStore.cs`; `SqliteSyncPayloadStore.cs`;
  `SqliteSyncStateStore.cs`; `SqliteChannelFavoriteStore.cs`.
- `src/OwnTV.Infrastructure.Catalog/{M3uPlaylistImporter,M3uVodCollector,XtreamCatalogImporter,StalkerCatalogImporter,StalkerVodImporter,TmdbVodClient}.cs`.
- `src/OwnTV.Infrastructure.Stalker/{StalkerVodSource,StalkerEpgSource}.cs`.
- `src/OwnTV.Core/F2/EpgFeeds.cs`; `src/OwnTV.Core/Domain/VodEpisodeMerge.cs`;
  `src/OwnTV.Core/Ports/PlaylistPreferences.cs`; `src/OwnTV.Core/Playback/DrmPolicy.cs`.
- `src/OwnTV.Desktop.App/Views/{ChannelLogos,VodArtwork,HeroImageLoader,MainWindow,MoviesView,GuideView}.*`;
  `src/OwnTV.Desktop.App/{App,AppServices,AppPaths}.cs`.
- `src/OwnTV.Application/Vod/{VodLibraryService,HomeLibraryService,TrendingService,VodDownloadService}.cs`.
- `src/OwnTV.Infrastructure.Network/{NetworkClientFactory,DnsWire}.cs`;
  `src/OwnTV.Core/F2/NetworkConfig.cs`.
- `src/OwnTV.Backup.Own/{AssetFileStore?}` not claimed; actual `AssetFileStore`
  is `src/OwnTV.Infrastructure.Storage/AssetFileStore.cs`.
- Tests `EpgPersistenceTests`, `EpgSourceTests`, `VodLibraryLazyEpisodesTests`,
  `VodLibraryPagingTests`, `VodMetadataBatchTests`, `VodWriterResyncTests`,
  `M3uVodTests`, `M3uPhase3Tests`, `AssetFileStoreTests`, `ChannelLogos`
  related tests where present, `SyncPersistenceTests`, `F8SportsCacheTests`,
  `SportsF7DataTests`, `SourceFilterTests`, `VodCategoryFilterTests`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `EpgRepository`, `EpgCacheFiles`, `CatalogSyncScheduler`, `AutoRefresh`, `SyncSupport`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`.

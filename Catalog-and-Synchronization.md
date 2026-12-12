# Catalog and Synchronization

## Purpose

Document verified catalog import, query, filtering, synchronization, stable
identity, update / prune rules, source scope, scheduling, local-sync boundary,
persistence, error recovery, cancellation, tests, upstream differences, and
limitations at OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`,
version `0.3.3`.

## Overview

Two meanings of “synchronization” are separate:

1. **Provider catalog synchronization** refreshes `m3u`, `xtream`, `stalker`
   source content into SQLite.
2. **Local Sync** exchanges selected replicated facts with paired OwnTV peers;
   it is not a provider stream downloader. See [Synchronization](#local-sync)
   and [Application Data Flow](Application-Data-Flow).

Shared catalog output `sources`, `categories`, `channels`, `vod_titles`,
`vod_episodes`, `epg_programmes`, per-profile facts. `CatalogChanged`,
`EpgChanged`, `ProgressChanged`. Query-time filters don't delete data.

## Catalog import

### Common output

`CatalogChannelDraft`, `CatalogSourceDescriptor`, `CatalogSourceWriteResult`;
`ChannelNameCleanup`, `ChannelNameCleanupSettings`; `CatalogText`. `Channel`,
`Category`, `Source`, `Programme`, `VodTitle`, `VodEpisode`. `SyncScopeChoice`.
`PlaylistImportRequest`, `PlaylistImportProgress`, `PlaylistImportResult`;
`VodImportRequest`, `VodImportResult`, `VodCatalogBatch`; provider results
`XtreamLibraryImportResult`, `M3uLibraryImportResult`, `StalkerLibraryImportResult`,
`SourceResyncResult`. `CatalogImportSession`, `CatalogWriter`, `SqliteVodWriter`.

### Live TV

- `CatalogImportSession.Add`, `ResolveCategory`, `Commit`, `Dispose`.
- Native IDs; category matching; `SortKey`; `Name`, `NameSearch`, `SortKey`;
  `StreamUrl`, `LogoUrl`, `IsRadio`; `Catchup*`, `EpgChannelId`, `DirectSource`,
  `DrmScheme`. `Channel.Catchup`, `CatchupDays`, `CatchupSource`, `CatchupType`,
  `CatchupCorrectionMin`.
- Source-specific native IDs in [Domain Model](Domain-Model),
  [Xtream Integration](Xtream-Integration), [M3U Integration](M3U-Integration),
  [Stalker Integration](Stalker-Integration).
- Source `sync_live`, `sync_movies`, `sync_series`, `SyncScopeChoice`.
- `SqliteChannelQuery.StreamAsync`, `SqliteCatalogStats`, `SqliteCategoryQuery`;
  `KidsChannelQuery`.

### VOD + series

- `SqliteVodWriter.ReplaceSourceAsync`, `UpsertSourceAsync`,
  `UpsertTitleSectionAsync`, `UpsertEpisodesAsync`, `DeleteEpisodesAsync`,
  `InvalidateEpisodeCachesAsync`, `MarkEpisodesSyncedAsync`, `DeleteSourceAsync`.
  Private `WriteTitlesAsync`, `WriteEpisodesAsync`, `PruneAsync`, and
  `PruneTitleSectionAsync` helpers are called internally.
- `VodTitle.Key`, `VodKey`, `NativeId`, `Kind`, `CategoryName`, `StreamUrl`,
  `PosterUrl`, `BackdropUrl`, `Year`, `Rating`, `DurationSecs`, `Plot`,
  `GenresJson`, `AddedAtMs`, `ProviderName`. `VodEpisode`, `SeasonNumber`,
  `EpisodeNumber`, `Name`, `StreamUrl`, `StillUrl`, `Plot`, `DurationSecs`,
  `AirDate`, `NativeId`. `VodMetadata`. `VodKind.Movie`, `VodKind.Series`.
- Series episodes are lazy in verified Xtream / Stalker / M3U-shared-series
  paths; no full per-series `get_series_info` / episode download during initial
  series catalog sync unless source importer explicitly reads it. `VodEpisodeMerge`,
  `EpisodeOrder`, `episodes_synced_at`. `InvalidateEpisodeCachesAsync`.
- VOD state `vod_favorites`, `vod_history`, `vod_progress`, `vod_hidden`,
  `vod_downloads`, per-profile `ProfileId`, stable `ItemKey`, `VodKey.Value`.
  `vod_locked_categories` is global, keyed by `category_name`, with `locked`;
  it is not per-profile. No claim per-profile state is recreated after prune.

### Source registration

`CatalogWriter.EnsureSourceAsync`, `EnsureSourceWithStatusAsync`, `UniqueNameAsync`,
source matching `kind`, `url`, `username`, `name`, `PreserveProviderConfig`.
`Source.ImportOrigin`, `Url`, `UpdatedAtUtc`. `Source.Kind`. `M3uSources.RepairAsync`,
`StalkerSources.RepairAsync`, `StalkerSources.MergeLegacyAsync`, `LegacySourceMerge`.
`AppServices` `CatalogChanged`. No `Source.Kind` conversion verified.

## Catalog queries and filtering

### Live query contract

`ChannelFilter`, `AfterKey`, `PageSize`, `SourceId`, `CategoryId`, `Search`,
`ChannelId`, `Channel`. `MobileChannelQuery`, `IChannelQuery`. Keyset pagination
ordered `(sort_key,source_id,native_id)`. `PageSize` clamp `1..10000`; fetch
`pageSize + 1`; cursor `Cursor`, `CursorSeparator`, `Cursor.Encode`,
`Cursor.TryDecode`; `AfterKey`; search via FTS4 `channels_fts` MATCH with
`nameSearch` LIKE fallback (see Global channel search below);
source / category; `deleted=0`; source `sync_live`. `KidsChannelQuery` applies
`AdultCategoryClassifier`, `Categories`, `isKids`; `ChannelDisplayName`.
`GuideChannel`, `GuideWindow`, `ListGuideChannelsAsync`, `ListEpgKeysAsync`,
`ListStalkerChannelIdsAsync`; `EpgKey` `native_id` before `#`. `GuideView`
groups variants, `ChannelChoiceWindow`, `GuideRow`, `GuideCell`. `LiveView`
and Home share `MainWindow.OpenChannelAsync`. `Live TV`, `Movies`, `Series`
navigation; `Radio` `IsRadio`. `SqliteCategoryQuery`; `CategoryVisibility`.
`SqliteCatalogStats.GetCountsAsync`, `GetSourceCountsAsync`, `SourceCounts`;
`CatalogCounts`. `SourceManager` not separate class; `AppServices.Sources`.

### Global channel search (FTS4)

Verified at Windows commit `e5382fcf1ae105601bf6faf308626d6ef558c7ad`
(W8-1 `8dac37902b6802428f1b1df0e2dfea56121f0e1e`, W8-2
`b81cf3f3a246837bf915761a90c46175d23cec04`, validation
`9dca4c4374d07c3225928e464b20e875ecfa08c9`, closeout
`d58897539d2e29f17d7ea8b9be62d0869a56ff30`). Entry point is
`IChannelQuery.StreamAsync(ChannelFilter)` (`src/OwnTV.Core/Ports/Queries.cs`),
implemented by `MobileChannelQuery.StreamAsync` / `ReadPageAsync`
(`src/OwnTV.Infrastructure.Storage/MobileChannelQuery.cs`):

- `FtsQuery.Build` (`src/OwnTV.Core/FtsQuery.cs`, W8-1) is a port of upstream
  Core `SearchReader.ftsQuery`: input is split at every character that is not a
  Unicode letter (`\p{L}`) or decimal digit (`\p{Nd}`), each token becomes a
  prefix term (`token*`), terms are space-joined (implicit AND). It returns
  `null` when nothing tokenizable remains (empty / symbols-only input).
  Tokenization walks `Rune`s with explicit Unicode categories, not a regex, to
  reproduce Kotlin/JVM code-point semantics for supplementary-plane letters.
  No case folding, diacritic removal or normalization is done by the builder;
  the FTS4 `unicode61` tokenizer handles case / diacritics at match time.
  User-supplied FTS operators (`OR`, `NOT`, `NEAR`, quotes, parentheses) become
  literal prefix terms.
- When `FtsQuery.Build(filter.Search)` returns an expression, `ReadPageAsync`
  adds one parameterized predicate: `c.id IN (SELECT rowid FROM channels_fts
  WHERE channels_fts MATCH $fts)`. When it returns `null` (tokenless input),
  the previous escaped substring search is kept:
  `COALESCE(w.nameSearch, '') LIKE $search ESCAPE '\'` via
  `CatalogText.LikePattern`. Empty / absent search applies no search filter.
- All other `StreamAsync` behaviour is unchanged by W8-2: `deleted=0`,
  source `syncLive=1`, category-visibility exclusion, source / category
  filters, `sortKey` ordering and keyset (tuple) pagination.
- `ListGuideChannelsAsync` (Guide-scoped, `remoteId` containing `#`, optional
  category) was deliberately **not** migrated: it still searches with the
  `nameSearch` LIKE predicate.
- Keyset `(sortKey, sourceId, remoteId)` tuple uniqueness is **by
  construction in the importers, not guaranteed by the schema**: the Room
  `channels` table has a `UNIQUE(sourceId, remoteId)` index
  (`index_channels_sourceId_remoteId`,
  `src/OwnTV.Infrastructure.Storage/Mobile/MobileSchema.Generated.cs`),
  and SQLite treats `NULL`s as distinct in a unique index, so a `NULL`
  `remoteId` would not be prevented. The W8-2 closeout regression test
  `ImportPath_NeverProducesNullOrDuplicateKeysetTuples`
  (`MobileChannelQueryFtsValidationTests`) locks the property through the
  real M3U import path (`MobileM3uPlaylistImporter`): duplicate URLs
  collapse via upsert-by-`remoteId`, every imported channel has a non-null,
  non-empty `remoteId`, and no duplicate keyset tuple is produced.
- There is **no 2-character minimum-query gate in Windows**: a 1-character
  tokenizable search builds, e.g., `a*`. Upstream Mobile's
  `SearchViewModel` (`MIN_QUERY = 2`, commit
  `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`) gates its global search screen
  at the UI layer before delegating to Core `SearchReader`; Core
  `SearchReader.search` itself has no such length gate. The divergence is
  therefore Windows-vs-Mobile-UI, not Windows-vs-Core.

Targeted tests were run for this documentation update at `e5382fc`:
`FtsQueryTests` 33/33 passed (OwnTV.Core.Tests), and the storage-side
filtered run `--filter "FullyQualifiedName~Fts|FullyQualifiedName~LikeEscaping"`
91/91 passed (OwnTV.Infrastructure.Storage.Tests; includes
`FtsQuerySqliteTests`, `MobileChannelQueryFtsTests`,
`MobileChannelQueryFtsValidationTests`). No full-suite claim is made here.

### Global VOD search (FTS4) and LIKE escaping

Verified at Windows commit `e5382fcf1ae105601bf6faf308626d6ef558c7ad`
(W8-3 `fb68ee25c173713319ea334581b7a40a98ce8658`, W8-4
`e5382fcf1ae105601bf6faf308626d6ef558c7ad`). Entry points:
`VodLibraryService.LoadCoreAsync`
(`src/OwnTV.Application/Vod/VodLibraryService.cs`) builds the `VodFilter`,
and `MobileVodQuery.BuildListSql`
(`src/OwnTV.Infrastructure.Storage/MobileVodQuery.cs`) builds the SQL:

- `VodFilter.GlobalSearch` (`src/OwnTV.Core/Domain/Vod.cs`, default
  `false`) is the opt-in reproduced from upstream Mobile's global search:
  it is set to `true` **only** by `VodLibraryService` for the
  All-categories library search (`GlobalSearch: string.IsNullOrEmpty(category)`;
  Favorites / History are non-empty special categories, so they never set
  it), and mirrored by `MobileVodQuery.CountAsync` with the same
  `string.IsNullOrEmpty(category)` rule, so `CountAsync` and `ListAsync`
  agree. No other caller sets the flag (verified by source search at
  `e5382fc`).
- When `GlobalSearch` is set and `FtsQuery.Build(filter.Search)` returns an
  expression, `BuildListSql` adds one parameterized predicate per kind:
  `t.id IN (SELECT rowid FROM movies_fts WHERE movies_fts MATCH $fts)` for
  movies, `series_fts` for series — the same `searchListFts` pattern as
  upstream Core `MovieDao` / `SeriesDao` behind `SearchReader.search`.
  Tokenless input (`Build` returns `null`) keeps the LIKE path below.
- Category-scoped, Favorites and History searches keep the folded
  `nameSearch` LIKE substring semantics (upstream Mobile's folder-scoped
  DAOs do the same); the W8-3 commit also left Trending-matching search on
  that path, and no `GlobalSearch` setter was found for it at `e5382fc`.
- **Intentional loss, global search only:** mid-word substring no longer
  matches there — every term is a token-prefix term, implicit AND, any
  order (e.g. global `vora` does not match `Évora`, while local category
  search for `vor` still does). This is the accepted upstream trade-off
  documented in Core `SearchReader.ftsQuery`, not a Windows regression.
- W8-4 fixed the single remaining LIKE site in `MobileVodQuery`
  (`BuildListSql` fallback branch, used by category / Favorites / History
  and by tokenless global searches): the pattern is now built with
  `CatalogText.LikePattern` (`src/OwnTV.Infrastructure.Storage/CatalogText.cs`,
  folds via `TextSearch.Fold`, escapes `%`, `_` and `\` with a backslash)
  and matched with `ESCAPE '\'`, preserving substring semantics with
  literal `%` / `_` / `\`. This replaces the pre-W8-4 space-substitution
  (`%` / `_` replaced by spaces, no `ESCAPE`). `LikePattern` returns `null`
  exactly when the folded term is empty, which applies no search filter.
  The FTS path is untouched by W8-4.

Tests at `e5382fc`: `MobileVodQueryFtsTests` (FTS semantics, global-vs-local
mid-word behaviour, tokenless fallback, Count/List agreement, preserved
sync/hidden/locked filters, pagination) and
`MobileVodQueryLikeEscapingTests` (literal `%` / `_` / `\` vs wildcards for
movies and series, substring preservation, Count/List parity, pagination);
included in the 91/91 filtered storage run stated above.

### Category filter

`SourceFilterPreferences`, `SourceFilterStore`, `SourceFilter`, `sources.categoryRegex`,
`sources.showHiddenCategories`, `CategoryNameFilter`, `CategoryNameFilter.Compile`,
`CategoryNameFilter.IsMatch`, `CategoryVisibility.ReadPreferencesAsync`,
`CategoryVisibility.ExcludedIdsAsync`, `CategoryVisibility.AppendExclusion`;
`VodCategoryVisibility`, `VodCategoryFilter`, `AdultCategoryClassifier`.
Regex applies to category name; allowlist when regex non-empty unless
`showHiddenCategories`; filters applied before pagination in verified query
paths; changing filter doesn't delete catalog. `sources.categoryRegex` global,
not per-source `category_regex` (V5 temporary removed V6). Kids profile adds
filtering. `CategoryNameFilter` invalid regex behavior according implementation;
no invented error type. `CategoryNameFilter.Compile` returns null for no / invalid
regex in `CategoryVisibility`, verified call. `CatalogChanged` after saving.

### VOD query contract

`VodFilter`, `VodSort`, `VodCategoryInfo`, `VodCategoryKeys`, `VodSpecialCategory`,
`VodCategoryKeys.All`, `Favorites`, `History`, `__favorites__`, `__history__`;
`VodFilter.Category`, `Search`, `Sort`, `Offset`, `Limit`, `ProfileId`,
`UnlockedCategories`, `KidsOnly`, `GlobalSearch` (W8-3, default `false`);
`MobileVodQuery` (current `MobileDatabase` implementation; `SqliteVodQuery`
is the legacy contract it reproduces). Search: All-categories global search
via `movies_fts` / `series_fts` MATCH (`FtsQuery.Build`), category /
Favorites / History via folded `nameSearch` LIKE with literal escaping
(see [Global VOD search (FTS4) and LIKE escaping](#global-vod-search-fts4-and-like-escaping));
sort `VodSort.Provider`, `Name`, `Rating`, `Added`; paging `Limit`, `Offset`,
`Total`, `DefaultPageSize`, `PageSize`. `VodLibraryService.LoadAsync`,
`LoadPageAsync`, `MoreInCategoryAsync`, `GetAsync`, `MoviesView`, `Series`,
`MovieDetailView`. SQLite category listing is `SqliteVodQuery.ListCategoriesAsync`.
Per-profile favorites / history / progress / hidden. `PinGate`, `VodLockedCategories`.
No title deletion just to hide. `CatalogTreeNodes`, `VodCategoryInfo`.
`ChannelFavorites` live favorites in `sync_facts`; `SqliteChannelFavoriteStore`.
`WatchHistory`, `SqliteWatchHistory`, `watch_history`, `VodHistory`.

### Programme query

`Programme`, `Programme.ChannelKey`, `StartUtc`, `EndUtc`, `Title`, `Description`,
`CatchupUrl`, `SourceId`. `SqliteProgrammeQuery`, `EpgPriority`, `FeedDedupe`,
`EpgFeed`, `EpgFeed.Id`, persisted `epg_feeds.sort_order`, app `EpgFeeds`,
`SqliteEpgFeedStore`; `GuideWindow.FromUtc`, `ToUtc`, `SlotMinutes` (Core field;
no separate Windows query claim),
`IProgrammeQuery.ListAsync`, `StreamAsync`. Programme window filter `start_ms <
to && end_ms > from`; channel filter in memory after SQL window; `EpgPriority`
only `ListAsync`, not necessarily `StreamAsync`. `PlayerView`, `GuideView`.
No claim `SqliteProgrammeQuery` applies `SlotMinutes`. See [Playback and EPG](Playback-and-EPG).

## Re-sync + synchronization rules

### Commands

`AppServices.ResyncSourceAsync`; `SourceResyncResult`; `removeMissing`;
`PlaylistPreferences`; `NameCleanup`. Source kind dispatch. `CatalogChanged`;
`QueueTrendingRefresh`. Source re-sync honors `SyncLive`, `SyncMovies`,
`SyncSeries`; `Off` not fetched / shown; `Later` background; `Now`.
`SyncScopeChoice`. Source add / edit scope changes; `ScopeTurnedOn`.
`AppServices.ImportXtreamSourceAsync`, `SyncRemainderAsync`, `SyncRemainder`,
`SyncStalkerSourceScopeAsync`. `SyncRemainderAsync` only existing persisted
Xtream; Stalker separate. No `SyncRemainderAsync` for M3U claimed.

### `removeMissing` effects by provider

| Provider | Content | `removeMissing=false` | `removeMissing=true` | Source identity | Empty / partial safety |
|---|---|---|---|---|---|
| Xtream live | Channels + categories. | Existing stale retained. | `ReplaceExisting` → `PruneLiveAsync`. | `(source_id,native_id)`, `native_id`, EPG key + stream id. | `ShouldPrune`; if `stored<=100`, prune; else only prune if `stale <= stored*0.5`. If session failure, rollback / restore. |
| Xtream Movies | `vod_titles kind=Movie`. | No stale prune. | `UpsertTitleSectionAsync prune`. | `movie:{stream-id}`. | `PruneTitleSectionAsync`; `existing.Count > 100 && stale.Length > existing.Count * .5` skip prune; empty / incomplete behavior verified provider-specific. |
| Xtream Series | `vod_titles kind=Series` + episodes. | No stale prune; episode cache invalidated on re-import. | `UpsertTitleSectionAsync prune`. | `series:{series-id}`, episode native IDs. | Same shrink check; stale series removes matching episodes; `InvalidateEpisodeCachesAsync`. |
| M3U live | Channels + categories. | Keep stale. | `ReplaceExistingChannels=true`. | SHA256 URL hash + optional `tvg-id`. | Transaction; no stale if no incoming live; failure rollback; no claim live shrink guard in `CatalogWriter`. |
| M3U VOD + series | Titles + episodes. | Keep stale. | `PruneMissingVod` / `PruneMissing`. | `m:`, `series:`, `e:` stable hashes. | `PruneAsync`; prune only kinds present; empty live-only doesn't prune VOD; no `PruneTitleSectionAsync` shrink guard in verified M3U. |
| Stalker live | Channels + categories. | Keep stale. | `ReplaceExisting`. | `native_id`, `Cmd`, `StreamUrl`, `stalker:`. | Transaction; no created source cleanup shown; no stale if no incoming + replace? if `replaceExisting=true`, old deleted in transaction then incoming added; failure rollback. |
| Stalker VOD + series | Titles + episodes. | Keep stale. | `PruneMissing`. | `m:`, `s:`, `stalkervod:`. | `PruneMissing && includeMovies && includeSeries` required for full `PruneAsync`; empty / unreachable catalogue keeps existing; partial warnings nuance. |

### Update behavior

- `CatalogImportSession.ON CONFLICT` upsert fields; `version_ms`; `deleted=0`;
  `_versionMs`; no claim unchanged provider rows are skipped in Windows M3U;
  Windows always writes incoming. Upstream Core has hash-diffed stable upsert
  verified separately; not silently attributed to Windows.
- `SqliteVodWriter` `ON CONFLICT DO UPDATE`; stable local IDs + per-profile
  state in verified `SqliteVodWriter` source. `VodEpisodeMerge`; no provider
  history loss claimed without test. `Prune*` deletes stale provider title /
  episodes only when `removeMissing` + guards. No blanket per-profile deletion.
- `CatalogWriter.BeginImportAsync replaceExistingChannels=true` deletes old
  live channels / categories inside transaction; failed import rollback; VOD
  handling separate.
- Source `UpdatedAtUtc`, `FetchedAtUtc`, `EpgLastSyncUtc`, `VodMetadata.FetchedAtMs`,
  `episodes_synced_at`, `PlaylistRefresh`. No universal “unchanged skipped”
  or per-row `fetched_at_ms` on catalog channels beyond `version_ms`.

### Auto refresh + periodicity

`PlaylistPreferences`, `PlaylistRefresh`, `PlaylistRefreshMode`, `PlaylistRefresh.Parse`,
`Serialize`, `Threshold`, `ManualDays`. App startup only in inspected Windows:
`App.OnStartup` calls `RefreshDuePlaylistsAsync`; `RefreshDuePlaylistsAsync`
called there, not recurring `DispatcherTimer`. `PlaylistRefreshMode.Startup`
always; `Hours6`, `Hours12`, `Manual` when stale; `Off`. `Manual` doesn't itself
create timer. EPG `RefreshDueEpgSourcesAsync`, `RefreshDueEpgFeedsAsync` at
startup; `EpgRefreshHours`, `epg.feed_refresh_hours`, `EpgLastSyncUtc`,
`EpgFeed.LastSyncAtMs`. No verified periodic in-process recheck after startup.
Upstream Core `AutoRefresh` verified supports foreground + scheduler; **not
claimed Windows.** Manual `ResyncSourceAsync`, `RefreshEpg*` available.

## Local Sync

`OwnTV.Sync.Local`. `SyncCoordinator`, `SyncEndpointHandler`, `LocalSyncServer`,
`MergeEngine`, `HmacRequestSigner`, `PairingState`, `SyncProtocol`,
`SyncProtocolMode.Core`, `SyncProtocolMode.Legacy`. `SyncPreferences`,
`CoreDefaultSections`, `CoreDefaultGapMs`, `Sections`, `GapMs`, `AutoSyncEnabled`,
`SyncPreferences.Protocol`, `SyncProtocol.CoreManualPort`, `CoreAutoSyncPort`,
`SyncProtocol.CorePayloadVersion`, `Version`, `Core*` routes. `SyncState`,
`SyncPayloads`, `SyncFacts`. `SqliteSyncPayloadStore`, `SqliteSyncStateStore`,
`SqliteSyncSettings`, `SqliteDeviceIdentity`. `SqliteChannelFavoriteStore`,
`watch_history`, `vod_*`, `SyncFacts`. `PairedDevice`, `AutoSyncAgreement`,
`sync_nonces`. `.own`, `BackupPayload`, `BackupSection`, `Fact`, `EntityVersion`,
`MergePolicy`, `MergePreview`, `MergeResult`, `SyncPreviewReport`. `F2BackupFacts`,
`SportsBackupFacts`. Source Xtream / EPG / proxy / DNS facts in `AppServices`.
Provider sources are not all automatically synced as provider content; verified
local-sync contract must be consulted.

### `SyncCoordinator.SyncDeviceAsync`

1. `ResolveEndpointAsync`.
2. `ProtocolCapabilities`, `Version`, `Sections`, `LocalPort`, `GapMs`.
3. `NegotiateAsync`.
4. `ExportAsync` local `_payloads`.
5. Remote `.own` `ReadAsync`.
6. `AllowedSections`, `AutoSyncAgreement`, remote capabilities.
7. `MergeEngine.Merge`, `MergeInput`, `local`, `remote`, `allowed`, timestamp,
   `Policy=Merge`, `MergePolicy`.
8. `SyncPayloads.ApplyAsync`.
9. If changes, encode merged `.own`, `ImportAsync`.
10. `RecordSuccessAsync`; `SyncReport`, `SyncStatus`.
`RunOnceAsync`, `RunDeviceAsync`, `RunAsync`, `PreviewAsync`, `StartBackgroundAsync`,
`StopBackgroundAsync`, `_runGate`, `_gapMs=max(15000,gapMs)`. `PreviewAsync`
doesn't apply / upload; `MergePolicy` preview. `AppServices.PreviewSyncAsync`;
`PreviewBackupAsync`. `AppServices.SetAutoSyncAsync`, `StartSyncAsync`.
No full `MergeEngine` rule dump; inspect source for conflict winners, tombstones,
`EntityVersion`, `updated_at_ms`, `device_id`, `deleted`, section keys. Verified
tests `MergeEngineTests`, `SyncPersistenceTests`, `ProtocolFixtureTests`,
`CoreProtocolTests`, `LocalSyncIntegrationTests`, `CoreContractAlignmentTests`,
`HmacRequestSignerTests`, `SyncProtocolTests`. No real peer tested here.

## Persistence operations + consistency

`SqliteTransaction`; `CatalogImportSession`; `SqliteVodWriter`; `SqliteEpgStore`;
`CatalogWriter`; `StorageDatabase`. SQLite `foreign_keys`, `busy_timeout`, WAL,
transaction. `SyncScope`. `CatalogWriter.DeleteSourceAsync`, `AppServices.DeleteSourceAsync`;
`CatalogWriter.ClearAsync`, `AppServices.ClearChannelsAsync`. `SqliteVodWriter.DeleteSourceAsync`.
`SqliteCatalogStats`. No provider network transaction can roll back external
side effects. No claim distributed transaction across source providers / peers.
No claim profile data always deleted on source removal; verified retained in
`CatalogWriter`. No claim `removeMissing` bypasses shrink checks; verified
only verified `removeMissing` + guard combination.

## Error handling + cancellation

- `ArgumentException`, `ArgumentNullException`, `InvalidOperationException`,
  `FormatException`, `HttpRequestException`, `JsonException`, `SqliteException`.
- Xtream rollback + `AggregateException`; M3U rollback + created source cleanup;
  Stalker verified source/session partial; source-specific warnings. No claim
  every error leaves no source row.
- `CatalogImportSession.Dispose` rollback; session commit; source session
  transactions; `XtreamCatalogRollback.RestoreAsync`, `RollbackCreatedAsync`,
  `DiscardAsync`. `AppServices.ApplyXtreamSourcePreferencesAsync` rollback.
- Source `Epg` failure separate from provider catalog sync failure; EPG errors
  don't automatically roll back catalog unless caller combines operations.
- `SyncReport` errors per peer; `SyncStatus.Failed`; `OperationCanceledException`.
- `CancellationToken`; `AppServices._lifetime`; UI `CancellationTokenSource`;
  `CancellationToken.None` in verified background / cleanup calls. No claim
  cancellation restores external provider state. No claim source re-sync is
  atomic across all VOD / live / EPG phases.
- `AppLogger`, `SetStatus`, `UiProgress`, `CatalogChanged`, `EpgChanged`.

## Upstream comparison

| Behavior | Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|---|
| Xtream sync | `XtreamSyncer`, `SyncManager`, `SyncContentTypes`, `SyncScopeChoice`, per-category fallback, stable upserts, prune shrink, `PHASE_CONCURRENCY`. | Core-backed. | `XtreamCatalogImporter`, `SyncRemainder`, `Prune*`. | Partially verified | No verified per-category fallback; concurrency + stable-ID + prune + scheduling differences. | Real panel + diff test. |
| M3U sync | `M3uSyncer`, `LocalPlaylistFile`, `M3uVod*`, stable synthesized keys, `Replace` / `Prune`, `AutoRefresh`. | Core-backed + local `.m3u` / `.m3u8`. | `M3uPlaylistImporter`, `M3uVodCollector`, `SqliteVodWriter`. | Partially verified | Key scheme + prune shrink + scheduling + headers + content-classification differences; explicit `live` conditions verified in M3U. | Sample corpus + provider test. |
| Stalker sync | `StalkerSyncer`, `get_all_channels`, `get_ordered_list`, paged per-genre / per-category, `AdaptivePortalLimiter`, `CatalogBackfill`, `SyncScopeChoice`, `is_series`. | Core-backed. | `StalkerCatalogImporter`, `StalkerVodSource`, `StalkerVodImporter`, `SyncScope`. | Partially verified | Fallback + concurrency + `is_series` + `Catchup*` + scheduling + prune partial differences. | Real portal + partial test. |
| Catalog query | `SyncSupport`, DAOs, `EpgMatcher`, `CatalogText`, `CategoryVisibility`, `VodCategoryVisibility`, `Kids`, `Paging`; global search `SearchReader.ftsQuery` -> `ChannelDao.searchListDetailedFts` (`channels_fts MATCH`) and `MovieDao` / `SeriesDao.searchListFts` (`movies_fts` / `series_fts MATCH`), substring LIKE fallback (`searchListDetailed` / `searchList`) when `ftsQuery` is `null`. | Mobile `GuideViewModel`, `Movies`, `Series`, `Live`, `Customize`, `Paging`; global search screen delegates to Core `SearchReader` (`SearchViewModel`, UI-gated at `MIN_QUERY = 2`). | `Sqlite*Query`, `CategoryVisibility`, `Kids`, `VodCategoryVisibility`; global channel search `MobileChannelQuery.StreamAsync` via `channels_fts MATCH` (`FtsQuery.Build`, W8-1/W8-2) with `nameSearch` LIKE fallback (see [Global channel search (FTS4)](#global-channel-search-fts4)); All-categories VOD search via `movies_fts` / `series_fts MATCH` (`VodFilter.GlobalSearch`, W8-3 @ `e5382fc`) with folded LIKE fallback, category / Favorites / History LIKE with literal `%` / `_` / `\` escaping (W8-4) (see [Global VOD search (FTS4) and LIKE escaping](#global-vod-search-fts4-and-like-escaping)). | Partially verified | No verified auto match; schema + filter + ordering + pagination + source scope differences. Channel/VOD search expression/fallback semantics verified against upstream at SQL/test level (filtered runs at `e5382fc`: `FtsQueryTests` 33/33, storage FTS/LikeEscaping 91/91; no full end-to-end LIKE-vs-FTS channel comparison yet); Windows keeps keyset `(sortKey, sourceId, remoteId)` pagination instead of upstream `nameKey` order + `LIMIT` cap, Guide-scoped search stays LIKE (spaces-only edge yields zero rows), and Windows has no 2-character minimum-query gate. | Query test matrix + end-to-end LIKE-vs-FTS comparison. |
| Local sync | `LocalSyncManager`, `LocalSyncClient`, `LocalAutoSync*`, `CatalogSync*` separate + `SyncScope`; `SyncProtocol`. | `LocalSyncViewModel`, `LocalAutoSyncViewModel`, `AddSourcePage`. | `SyncCoordinator`, `SyncEndpointHandler`, `MergeEngine`, `OwnBackup`, `SyncPreferences`. | Partially verified | Not provider catalog sync; protocol + fields + scheduling + merge scope differences. | Real peer. |
| Scheduling | `CatalogSyncScheduler`, `AutoRefresh`, `CatalogSyncWorker`, `EpgSyncScheduler`, `CatalogBackfill`. | `WorkManager`, mobile scheduler. | startup due checks + `DispatcherTimer` in views + `SyncCoordinator` local sync + startup EPG. | Partially verified | No verified recurring provider auto refresh; Upstream Core foreground + scheduler. | Long-running test. |

## Known limitations

- `GuideWindow.SlotMinutes` not claimed applied; no rendered guide test.
- `removeMissing` cannot override verified shrink checks, source `Off`, failed
  / empty / partial incoming, incomplete `include*`, already-current checks;
  exact per-provider nuances in provider pages.
- No claim hash-diffed “unchanged rows skipped” for Windows; upstream Core
  verified separately.
- **Search verification limits (W8):** there is no full end-to-end
  LIKE-vs-FTS channel comparison yet; channel FTS behaviour is verified at
  SQL level plus simulated-materialization tests
  (`FtsQuerySqliteTests`, `MobileChannelQueryFtsTests`,
  `MobileChannelQueryFtsValidationTests`), not against a real rendered
  search over a production catalogue.
- **Guide-scoped search edge (pre-existing, untouched by W8-2):**
  `MobileChannelQuery.ListGuideChannelsAsync` applies its LIKE predicate
  whenever `search is not null`; a spaces-only search therefore binds
  `CatalogText.LikePattern`'s `null` pattern (`LIKE NULL`) and yields zero
  rows. This pre-existing edge was deliberately not changed.
- **NFD typed queries:** `FtsQuery.Build` does not normalize Unicode, so
  decomposed (NFD) input splits at combining marks (`\p{Mn}` is not
  `\p{L}` / `\p{Nd}`), exactly as upstream Core's regex split does. This is
  faithful Mobile/Core behaviour, documented here rather than “fixed”.
- **Global-search semantics change (intentional):** global channel and
  All-categories VOD search moved from substring to prefix-term implicit
  AND in W8-2/W8-3; mid-word substring matches only in the LIKE paths
  (Guide-scoped channels; category / Favorites / History VOD).
- No auto matching, full upstream scheduler, `CatalogBackfill`, distributed
  transaction, real provider, or real peer verified.
- No test was run against a real provider / peer; full automated suite result
  recorded in [Build and Testing](Build-and-Testing).
- No secrets / private URLs / actual catalog content reproduced.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named paths / tests; Partially verified for full parity.
- **W8-1–W8-4 update (search only):** repository `ruievmonteiro/OwnTV.Windows`,
  commit `e5382fcf1ae105601bf6faf308626d6ef558c7ad` (range
  `be8d1f7a2935d682b33b53a83027732531fa13ab..e5382fcf1ae105601bf6faf308626d6ef558c7ad`;
  `8dac37902b6802428f1b1df0e2dfea56121f0e1e` FtsQuery,
  `b81cf3f3a246837bf915761a90c46175d23cec04` FTS channel search,
  `9dca4c4374d07c3225928e464b20e875ecfa08c9` validation tests,
  `d58897539d2e29f17d7ea8b9be62d0869a56ff30` keyset-uniqueness closeout test,
  `fb68ee25c173713319ea334581b7a40a98ce8658` global VOD FTS,
  `e5382fcf1ae105601bf6faf308626d6ef558c7ad` VOD LIKE escaping);
  **verification:** Verified by source + targeted test runs stated above.
  [`src/OwnTV.Core/FtsQuery.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Core/FtsQuery.cs)
  (`FtsQuery.Build`);
  [`src/OwnTV.Infrastructure.Storage/MobileChannelQuery.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Infrastructure.Storage/MobileChannelQuery.cs)
  (`MobileChannelQuery.StreamAsync`, `ReadPageAsync`, `ListGuideChannelsAsync` unchanged LIKE path);
  [`src/OwnTV.Core/Domain/Vod.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Core/Domain/Vod.cs)
  (`VodFilter.GlobalSearch`);
  [`src/OwnTV.Application/Vod/VodLibraryService.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Application/Vod/VodLibraryService.cs)
  (`LoadCoreAsync` sets `GlobalSearch` for All-categories only);
  [`src/OwnTV.Infrastructure.Storage/MobileVodQuery.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Infrastructure.Storage/MobileVodQuery.cs)
  (`BuildListSql`, `CountAsync` mirroring, single LIKE site);
  [`src/OwnTV.Infrastructure.Storage/CatalogText.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Infrastructure.Storage/CatalogText.cs)
  (`CatalogText.LikePattern`);
  tests `tests/OwnTV.Core.Tests/FtsQueryTests.cs`,
  `tests/OwnTV.Infrastructure.Storage.Tests/{FtsQuerySqliteTests,MobileChannelQueryFtsTests,MobileChannelQueryFtsValidationTests,MobileVodQueryFtsTests,MobileVodQueryLikeEscapingTests}.cs`.
- `src/OwnTV.Core/Ports/{IPlaylistImporter,Queries,Repositories,Epg,VodPorts,ChannelFavorites,PlaylistPreferences,ISourceFilterStore}.cs`;
  `src/OwnTV.Core/Domain/{Domain,Vod,SyncScopeChoice,ChannelNameCleanup}.cs`.
- `src/OwnTV.Infrastructure.Catalog/{M3uPlaylistImporter,M3uVodCollector,XtreamCatalogImporter,StalkerCatalogImporter,StalkerVodImporter,StalkerVodSource,M3uSources,StalkerSources,LegacySourceMerge}.cs`.
- `src/OwnTV.Infrastructure.Storage/{CatalogWriter,CatalogImportSession,SqliteChannelQuery,SqliteCategoryQuery,SqliteCatalogStats,SqliteVodQuery,SqliteVodWriter,SqliteProgrammeQuery,SqliteEpgFeedStore,SqliteChannelFavoriteStore,SqliteWatchHistory,SqliteSyncPayloadStore,SqliteSyncStateStore,SqliteSyncSettings,SqliteSourceRepository,XtreamCatalogRollback}.cs`.
- `src/OwnTV.Infrastructure.Storage/Migrations.cs`.
- `src/OwnTV.Application/{Vod,Profiles}`; `src/OwnTV.Application/Ports/ISyncCoordinator.cs`.
- `src/OwnTV.Sync.Local/{SyncCoordinator,SyncEndpointHandler,LocalSyncServer,MergeEngine,SyncProtocol,HmacRequestSigner,PairingState}.cs`;
  `src/OwnTV.Backup.Own/*`; `src/OwnTV.Core/F2/F2BackupFacts.cs`.
- `src/OwnTV.Desktop.App/AppServices.cs`; `App.xaml.cs`;
  `Views/{SettingsView,MainWindow,MoviesView,LiveView,GuideView,MoreView,LocalSyncView}.*`.
- Relevant tests `XtreamCatalogImporterTests`, `XtreamSeriesLazyEpisodesTests`,
  `M3uPlaylistParserTests`, `M3uPhase3Tests`, `M3uVodTests`, `StalkerCatalogImporterTests`,
  `StalkerVodTests`, `StalkerEpgTests`, `CatalogStorageTests`, `SourceResyncTests`,
  `SourceScopeTests`, `SourceCountsTests`, `PlaylistEditAndPruneTests`, `VodWriterResyncTests`,
  `VodLibraryPagingTests`, `VodLibraryLazyEpisodesTests`, `VodCategoryFilterTests`,
  `SourceFilterTests`, `KidsChannelQueryTests`, `MergeEngineTests`, `LocalSyncIntegrationTests`,
  `SyncPersistenceTests`, `ProtocolFixtureTests`, `CoreProtocolTests`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `SyncManager`, `XtreamSyncer`, `M3uSyncer`, `StalkerSyncer`, `SyncSupport`, `AutoRefresh`, `CatalogSyncScheduler`, `CatalogSyncWorker`, `CatalogBackfill`, `EpgMatcher`, `EpgAutoMatcher`, `DAOs`; W8 comparison also inspected `core/src/main/java/tv/own/owntv/core/content/SearchReader.kt` (`SearchReader.ftsQuery`, `SearchReader.search`), `core/src/main/java/tv/own/owntv/core/database/dao/ChannelDao.kt` (`searchListDetailedFts`), `core/src/main/java/tv/own/owntv/core/database/dao/{MovieDao,SeriesDao}.kt` (`searchListFts`), `core/src/main/java/tv/own/owntv/core/database/entity/FtsEntities.kt` (`ChannelFtsEntity`, `MovieFtsEntity`, `SeriesFtsEntity`, all FTS4 `unicode61`), and `core/src/test/java/tv/own/owntv/core/content/SearchFtsQueryTest.kt` (all at tag `core-1.0.72`).
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `AddSourceForm`, `AddSourcePage`, `LocalSyncViewModel`, `LocalAutoSyncViewModel`, `GuideViewModel`, `Movies`, `Series`, `Live`; W8 comparison also inspected `app/src/main/java/tv/own/owntv/mobile/ui/screens/search/SearchViewModel.kt` (delegates to Core `SearchReader`; `MIN_QUERY = 2` UI gate) and `app/src/main/java/tv/own/owntv/mobile/di/SearchModule.kt`.

# Live TV

## Purpose

Document verified Live TV catalog, categories, channels, source scope,
filtering, EPG linkage, playback, favorites, watch history, catch-up, radio,
DRM refusal, persistence, errors, cancellation, tests, upstream comparison,
and limitations at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

`ShellView.Live`; `MainWindow.OnNavigateLive`; `LiveView`; shared
`MainWindow.OpenChannelAsync`. `Channel`, `ChannelId`, `Category`, `Source`.
Channel native identity `(source_id,native_id)`; `ChannelId.SourceId`,
`ChannelId.NativeId`. Category `(source_id,name)`. `Channel.CategoryId`.
`Channel.Name`, `LogoUrl`, `StreamUrl`, `IsRadio`, `Catchup`, `CatchupDays`,
`CatchupSource`, `CatchupType`, `CatchupCorrectionMin`, `EpgChannelId`,
`DirectSource`, `DrmScheme`. `ChannelId.NativeId` first `#` segment is EPG key
in verified native-ID scheme. No claim every provider uses `#`; standalone
`ListGuideChannelsAsync` only includes channels where `instr(native_id,'#') > 0`
in inspected SQLite query. **Channels without `#` can still play but may not
appear in verified guide query.**

## Import

`CatalogWriter`, `CatalogImportSession`, provider importers; `CatalogChannelDraft`.
Source kinds [Xtream Integration](Xtream-Integration), [M3U Integration](M3U-Integration),
[Stalker Integration](Stalker-Integration). `Source.SyncLive`, `sync_live`.
Channel name cleanup, `SortKey`, `native_id`, `name_search`, `CategoryName`.
`M3uPlaylistParser.LooksLikeRadio`, `IsRadio`. Xtream live `is_radio=false`;
Stalker `IsRadio=false` shown. Radio is Live TV, not separate provider. No
invented Radio-only source kind.

## Query + filtering

`SqliteChannelQuery.StreamAsync`; `ChannelFilter`, `SourceId`, `CategoryId`,
`Search`, `PageSize`, `AfterKey`. Keyset `(sort_key,source_id,native_id)`.
`sort_key`, `name_search`, `CatalogText`, `CatalogText.LikePattern`. `deleted=0`.
Global `StreamAsync` search is FTS4 `channels_fts MATCH` with `nameSearch`
LIKE fallback since W8-2; Guide-scoped `ListGuideChannelsAsync` search
remains LIKE — see
[Global channel search (FTS4)](Catalog-and-Synchronization#global-channel-search-fts4).
Source + category + search. `CategoryVisibility`, `sources.categoryRegex`,
`sources.showHiddenCategories`, `CategoryNameFilter`. `KidsChannelQuery`,
`AdultCategoryClassifier`, `Categories`, `Profile.IsKids`, `CurrentProfile`.
`SqliteCategoryQuery`, `Category`, `SqliteCatalogStats`. `CatalogChanged`;
`ProfilesChanged`. Query-time filters don't delete. Source `sync_live` false
hides + skips. `GuideView.ListGuideChannelsAsync`, `EpgKey`, `CategoryId`,
`OnSearchChanged`, `HideWithoutEpgCheck`, `HideGuideChannelsWithoutEpg`. `GuideView` uses
channels with EPG key; it doesn't use only `channels.deleted`. `ChannelLogoCache`,
`ChannelLogoFallback`. `ChannelDisplayName`. `ChannelNameCleanup`.

`LiveView` renders; `MainWindow._channels`, `_channelsByKey`, `_providers`,
`_favoriteKeys`, `CatalogChanged`, `ReloadAsync`, `SearchBox`, `_searchTimer`.
Search applies to channel name search. `_liveCategoryOrder`, `SqliteCategoryQuery`,
`SqliteSourceRepository`. `MainWindow.ApplyFeatureVisibility`.
No rendered UI test run.

## Playback

`MainWindow.OpenChannelAsync(channel,category)`:

1. `IPlaybackUrlResolver.ResolveAsync(channel,CancellationToken.None)` on
   `Task.Run`.
2. `ResolvedPlayback`, `ResolvedPlayback.Url`, `UserAgent`, `Referer`.
3. `_currentChannel`.
4. `RecordWatchAsync(channel,category,ct)`, watch history, `RefreshHomeAsync`.
5. `ShowPlayerAsync`, `PlayerView.PlayAsync`, title `{Name} · {category}`,
   `LogoUrl`, `channel`, refresh callback `PlaybackResolver.ResolveAsync`.
6. Catch errors log + status + `MessageBox`; no fallback to insecure playback.

`PlayerView` `PlaybackRequest`, `IsLive=true` for Live TV; `Title`, `Speed`,
`HttpProxy`, `DrmScheme=channel.DrmScheme`; `PlaybackState`; `MpvPlayer`.
`PlayerView` `PlayAsync`, `PlayCoreAsync`, `StartPlaybackAsync`,
`StartPlaybackCoreAsync`. `MpvHost`. `MpvPlayer`. `MpvPlaybackError`. No VOD
`PlayVodAsync`. Previous / next `FindChannelNeighbour`, `ChannelRequested`;
Guide `ChannelRequested`, `SportsView`, Home callers shared. `GuideView.WatchGroup`
`ChooseChannel` variants. Live reconnect `LiveReconnectPolicy`, `ReconnectAsync`,
`_needsFresh`, `_refresh`; bounded attempts; provider-network reconnect in
Windows verified `LiveReconnectPolicy`; upstream `LiveReconnectPolicy`
comparison not exhaustive. External player optional; receives URL only; no
claim external reconnect.
Provider references `XtreamUrl.Live`, direct M3U streams, `stalker:{id}\n{cmd}`
→ `StalkerPlaybackUrlResolver` → `create_link`; output `ResolvedPlayback`.
DRM `DrmPolicy.Parse`, `DrmPolicy.IsUnsupported`, `DrmPolicy.UnsupportedErrorCode`;
no unprotected stream. No guarantee provider supports stream format / DRM
(DRM-declared streams refused; other streams provider-dependent).

## Favorites + history

`SqliteChannelFavoriteStore`, `IChannelFavoriteStore`, `ChannelFavorite`,
`ChannelFavoriteKeys`; `sync_facts` section `Favorites`, `EntityVersion`.
`MainWindow.FavoriteChanged`, `PlayerView.FavoriteChanged`, `_favoriteKeys`;
profile id `CurrentProfile?.Id ?? 1`; `SetAsync`; `ListAsync`. `ChannelKey`
`WatchKey`, `SourceId`, `NativeId`, `Name`. `watch_history`; `IWatchHistoryStore`;
`SqliteWatchHistory`; `RecordWatchAsync`. Favorites / history are per profile
in verified stores; no claim source removal always removes per-profile keys.
`MoreView`, `MoreLeafView`, `MoreLeafKind.Favorites`, `MoreLeafKind.History`.
`Home`, `Keep watching`, home hero. `CatalogWriter` doesn't create profile
favorites on import.

## EPG

`Channel.EpgChannelId`, `Channel.Id.NativeId`, `ChannelKey`. `Programme`.
`SqliteProgrammeQuery`, `GuideWindow`, `EpgPriority`. `PlayerView.LoadEpgAsync`
`now`, `next`, progress; `GuideView` full grid; `Catchup`. `Source.EpgEnabled`,
`EpgRefreshHours`, `EpgUseLogos`, `EpgStatus`, `EpgLastSyncUtc`, `EpgChannels`,
`EpgProgrammes`. Source kinds with `RefreshEpgAsync`: Xtream + Stalker only
for source EPG; standalone XMLTV feeds separate. M3U attaches XMLTV `EpgFeed`
not `AppServices.RefreshEpgAsync(sourceId)`. `RefreshDueEpgSourcesAsync`.
See [Playback and EPG](Playback-and-EPG).

## Catch-up

`Channel.Catchup`, `Channel.CatchupDays`, `Channel.CatchupSource`,
`Channel.CatchupType`, `Channel.CatchupCorrectionMin`, `Programme.CatchupUrl`.
`Source.CatchupDays`, `Source.CatchupPreferHls`, `Source.ServerTimeZone`.
`CatchupResolver`, `CatchupUrl`, `CatchupJumps`. `PlayerView.PlayCatchupAsync`,
`StepTimeshiftAsync`, `GoLiveAsync`, `OnCatchup`, `OnTimeshiftBackward`,
`OnTimeshiftForward`, `UpdateCatchupAvailabilityAsync`. `GuideView.OnWatchCatchup`.
No claim `Channel.Catchup` proves provider returns valid archive. Availability
vs resolution difference documented. See [Playback and EPG](Playback-and-EPG#catch-up-and-timeshift).

## Persistence

SQLite `sources`, `categories`, `channels`, `sync_facts`, `watch_history`,
`epg_programmes`, `settings`, `epg_feeds`. `CatalogWriter`, `CatalogImportSession`,
`SqliteChannelQuery`, `SqliteCategoryQuery`, `SqliteSourceRepository`,
`SqliteEpgStore`, `SqliteProgrammeQuery`, `SqliteChannelFavoriteStore`,
`SqliteWatchHistory`. No provider credential / DRM key output. Source `Url`
streams may contain provider-side sensitive URL components in local DB but no
actual value recorded. `CatalogWriter.DeleteSourceAsync`, `AppServices.DeleteSourceAsync`,
`CatalogWriter.ClearAsync`. Filters don't mutate.

## Error handling + cancellation

`ArgumentException`, `ArgumentNullException`, `InvalidOperationException`,
`HttpRequestException`, `JsonException`, `SqliteException`, `OperationCanceledException`.
Provider / resolver / playback errors logged + surfaced; playback `ShowError`,
`LocalizePlaybackError`, `MpvPlaybackError`, `DrmPolicy.UnsupportedErrorCode`.
`CancellationToken`, `_reload`, `_epgLoad`, UI sources. `CatalogImportSession`
transaction rollback; Xtream / M3U / Stalker source-specific; cancellation
not converted to empty success. No claim every async-void event handler has
uniform cancellation reporting.

## Tests

`CatalogStorageTests`, `CatalogWriterDeleteSourceTests`,
`CleanNamesImportTests`, `ChannelDisplayNameTests`, `ChannelNameCleanupTests`,
`ChannelFavoriteStoreTests`, `KidsChannelQueryTests`, `SourceFilterTests`,
`SourceCountsTests`, `SourceScopeTests`,
`PlaylistEditAndPruneTests`, `XtreamCatalogImporterTests`, `M3uPhase3Tests`,
`StalkerCatalogImporterTests`, `StalkerPortalSourceTests`, `EpgPersistenceTests`,
`EpgSourceTests`, `LiveReconnectPolicyTests`, `LiveBufferPolicyTests`,
`MpvStartLadderTests`, `F8PlaybackMatrixTests`, `DrmPolicyTests`, `SyncPersistenceTests`.
Only listed committed tests / inspected names; full suite passed in actual run;
no real provider / rendered test.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `ChannelEntity`, `CategoryEntity`, `SourceEntity`, `SyncManager`, Live TV + EPG + catch-up + DRM; stable keys. | `LiveTV`, Live screens, `AddSourceForm`, `Guide`, favorites / history, `PlayerScreen`, radio; Mobile supports broader playback. | `Channel`, `Sqlite*`, `MpvPlayer`, `Guide`, `Catchup`, `PlayerView`. | Partially verified | No full field / feature parity; `Catchup*` source-kind population differs; no DRM; single mpv; query details differ. | Real provider + rendered + feature matrix. |
| Scheduling | `CatalogSyncScheduler`, `AutoRefresh`, `EpgSyncScheduler`. | `Resync`, startup + `SyncScope`. | Partially verified | No full scheduler. | Long-run scheduling test. |

## Known limitations

- No rendered Live TV, real Xtream / M3U / Stalker, radio, archive, DRM,
  provider EPG, profile, or favorites runtime tested. Automated tests only.
- Explicit `live` M3U `type` / `tvg-type` blocks untagged progressive
  classification; contradictory VOD / series tags still win; source comment
  says `always wins`. See [M3U Integration](M3U-Integration).
- No claim Stalker `Catchup*`, Xtream `Catchup` fields, or M3U catch-up fields
  are populated by every importer; source-specific inspection governs.
- No auto matching verified. No `CatchupButton` visibility guarantee of
  provider archive; `CatchupResolver` can return null.
- No guide query result claimed for channels lacking `#` in native id.
- No protected stream can fall back to unprotected in-app playback; no key
  recovery / DRM. Verified external-player ordering discrepancy: source
  inspection doesn't prove DRM refusal runs before external dispatch.
- No source-kind conversion, cloud favorites, cloud history, or profile cloud
  sync claimed.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named source / tests; Partially verified for provider runtime.
- `src/OwnTV.Core/Domain/Domain.cs`; `src/OwnTV.Core/Ports/{Queries,Repositories,Epg,ChannelFavorites,PlaylistPreferences}.cs`;
  `src/OwnTV.Core/F2/{CatchupResolver,EpgFeeds}.cs`; `src/OwnTV.Core/Playback/DrmPolicy.cs`.
- `src/OwnTV.Infrastructure.Storage/{CatalogWriter,CatalogImportSession,SqliteChannelQuery,SqliteCategoryQuery,SqliteCatalogStats,SqliteSourceRepository,SqliteChannelFavoriteStore,SqliteWatchHistory,SqliteEpgStore,SqliteProgrammeQuery,SqliteEpgFeedStore}.cs`.
- `src/OwnTV.Desktop.App/{AppServices,StalkerPlaybackUrlResolver}.cs`;
  `Views/{MainWindow,LiveView,GuideView,PlayerView,MoreView,MoreLeafView,ChannelLogos}.*`.
- `src/OwnTV.Player.Mpv/{MpvPlayer,MpvPlaybackError,MpvStartLadder}.cs`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, Live TV, channel/category/source, EPG, catch-up, playback, DRM.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, Live TV screens, `AddSourceForm`, `PlayerScreen`, `GuideViewModel`, `README.md`.

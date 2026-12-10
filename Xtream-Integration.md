# Xtream Integration

## Purpose

Document verified Xtream Codes account handling, source creation / editing,
HTTP API operations, URL construction, live / VOD / series synchronization,
EPG / catch-up hooks, persistence, playback, cancellation, error recovery,
tests, upstream comparison, and limitations at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

Xtream source kind `xtream`. One panel is one `Source`; Live TV, Movies, and
Series share `source_id`. `XtreamCatalogImporter.ImportAsync` validates
`SourceName`, `ServerUrl`, `Username`, `Password`; trims server / username;
does not trim password. Server base removes trailing `/`. `XtreamUrl.Base`.
`XtreamAccount(ServerUrl,Username,Password,PreferHls,UserAgent)`.
`XtreamImportRequest` adds `CatchupDays`, `CatchupPreferHls`, `Referer`,
`ServerTimeZone`, `GiveUpMs`, `ReplaceExisting`, `NameCleanup`, `Live`,
`Movies`, `Series`, `SourceName`. No Xtream content is bundled.

## Source creation / editing

### Windows entry points

- `SettingsView.AddPlaylistAsync(kind="xtream",...)`; required server, username,
  password; optional User-Agent, Referer, `PreferHls`, `CatchupPreferHls`;
  per-section `SyncScopeChoice.Now`, `Later`, `Off`; `PlaylistRefresh`;
  `makeDefault` in shared method not exposed for Xtream add in shown branch;
  `CatchupDays` remains default on initial add in shown UI.
- `XtreamM3uLink.Parse` accepts provider M3U `get.php` links with username /
  password; optional `output=m3u8`, `output=hls`, or an `hls` key can
  set `PreferHls`; server / credentials extracted; M3U branch first calls
  `Xtream.IsXtreamAccountAsync`, then `AppServices.ImportXtreamAsync`.
- `AppServices.ImportXtreamAsync`, `ImportXtreamSourceAsync`.
- `AppServices.UpdateSourceDetailsAsync`, `UpdatePlaylistSourceAsync`; `name`
  must be nonblank (`ArgumentException` otherwise); blank `url` is converted to
  null, despite XML doc on `UpdateSourceDetailsAsync` saying blank name/address
  keeps current; `SqliteSourceRepository.UpdateSourceAsync` writes URL null;
  blank UA / Referer clears; blank Xtream username keeps current; blank Xtream
  password keeps current; Xtream `PreferHls`, `CatchupPreferHls`; sync scope;
  source provider `SaveProviderConfigAsync`.
- `SettingsView.LoadCatchupSourcesPanelAsync`, `SaveCatchupSourceAsync` can edit
  `CatchupDays` clamped `0..30`, `ServerTimeZone`, `GiveUpMs`, Referer,
  `CatchupPreferHls` for catch-up sources; `GiveUpMs` persisted but no runtime
  consumer verified.
- `AppServices.DeleteSourceAsync`, `ClearChannelsAsync`, `ResyncSourceAsync`;
  `CatalogWriter`, `SqliteSourceRepository`, `SqliteEpgFeedStore`,
  `PlaylistPreferences`, `SourceConnectionTest`.

### Source matching

`CatalogWriter.FindXtreamSourceIdAsync` matches `kind='xtream'`, `url`,
`username`. `EnsureSourceWithStatusAsync` finds `kind`, `url`, `username`,
`name` fallback for null URL, `user_agent` not part of identity; Xtream URL
`baseUrl`, `XtreamUrl.Base(account)`, source URL `baseUrl`, import origin
`baseUrl`. DB `ux_sources_kind_url_account`. Existing source provider fields
are updated; verified tests say unexposed fields survive re-add; password leading
/ trailing spaces are preserved; re-add does not create duplicate. Unique
display name `CatalogWriter.UniqueNameAsync`. Re-import does not reset saved
scope.

## HTTP operations

All Xtream API requests in `XtreamClient` are **HTTP GET**. `ReadStreamAsync`
adds optional `User-Agent`, uses `ResponseHeadersRead`, checks
`response.IsSuccessStatusCode`, disposes response on error. `XtreamUrl.Api`
URL-encodes `username`, `password`, extra query values where applied;
`XtreamUrl.Account`, `XtreamUrl.Api`, `XtreamUrl.Xmltv`, `XtreamUrl.Live`,
`XtreamUrl.Movie`, `XtreamUrl.Episode`, `XtreamUrl.Timeshift`,
`XtreamUrl.TimeshiftPhpAlternate`. **Referer** is persisted / passed to playback
only where implemented; `XtreamClient.ReadStreamAsync` shown does not add a
Referer header.

Base URL path `player_api.php`. `XtreamUrl.Account`: no `action`. Actions called
by inspected importers / EPG:

| Action / operation | Called for | Request details | Result |
|---|---|---|---|
| account status | `XtreamClient.AccountStatusAsync` | `XtreamUrl.Account`, no `action` | `XtreamAccountDetails` via `XtreamCatalogParser.Account`; `AuthOk` required before sections scheduled `Now`; server timezone / expiry / HLS / connections fields read when supplied. |
| `get_live_categories` | `CategoriesAsync(account,"live")` | category list | `XtreamCategory`; ID / name. |
| `get_vod_categories` | `CategoriesAsync(account,"vod" or "movie")` | VOD categories | `XtreamCategory`. |
| `get_series_categories` | `CategoriesAsync(account,"series")` | series categories | `XtreamCategory`. |
| `get_live_streams` | `LiveStreamsAsync(account,null)` in full source; `category_id` optional in client | `XtreamUrl.Api(account,"get_live_streams",extra)` | `XtreamLiveStream`; `stream_id`, `name`, `stream_icon`, `epg_channel_id`, `category_id`, `num`, `tv_archive`, `tv_archive_duration`, `direct_source`. |
| `get_vod_streams` | `VodStreamsAsync(account,null)`; `category_id` optional | `XtreamUrl.Api(account,"get_vod_streams",extra)` | `XtreamVod`; `stream_id`, `name`, `stream_icon`, `rating`, `plot`, `category_id`, `container_extension`, `added`. |
| `get_series` | `SeriesAsync(account,null)`; `category_id` optional | `XtreamUrl.Api(account,"get_series",extra)` | `XtreamSeries`; `series_id`, `name`, `cover`, `plot`, `rating`, `category_id`, `year`, `added`, `last_modified`. |
| `get_series_info` | `EpisodesAsync(account,seriesId)` | `&series_id={escaped}` | `XtreamEpisode`; seasons object or array, keyed / flat / array-of-seasons forms verified by `XtreamCatalogParserTests`. |
| `get_short_epg` | `ShortEpgAsync(account,streamId,limit)` | `&stream_id={escaped}&limit={clamped 1..100}`; called with `50`. | `XtreamScheduleEntry`; title, description, start / stop Unix ms. |
| `get_simple_data_table` | `ScheduleAsync(account,streamId)` | `&stream_id={escaped}`; `archivedOnly=true`. | `XtreamScheduleEntry`; archived schedule. |
| `ProbeHlsAsync` | `AppServices.ProbeXtreamHlsAsync`, source-specific checks if caller uses it; **not shown in Xtream source add** | `XtreamUrl.Live(account,streamId,hls:true)`; `Range 0-4095`; optional User-Agent. | `HlsProbeResult.Served`, `Busy` (`458`/`509`), `NotServed`, `Inconclusive`; checks `#EXTM3U`. |
| `XtreamUrl.Xmltv` | URL construction in Core | `xmltv.php` + encoded username/password. | No automatic XMLTV registration in inspected `XtreamCatalogImporter`. |

`XtreamClient.ArrayAsync` uses `JsonSerializer.DeserializeAsyncEnumerable<JsonElement>`,
allows trailing commas, skips JSON comments, only emits object items. Invalid
JSON / unexpected shapes follow verified `XtreamCatalogParser` tolerant reading
and `XtreamCatalogParserTests`; no promise arbitrary provider schemas are
accepted.

## Stream URL construction

- Live: `{base}/live/{username}/{password}/{stream-id}.{m3u8|ts}`; `.m3u8`
  when `PreferHls`, `.ts` otherwise. `XtreamUrl.PathSegment` percent-encodes
  UTF-8 except verified safe path characters; credentials are path-segment
  encoded. `DirectSource` can be stored but not claimed preferred for normal
  live playback; upstream `direct_source` last-resort note was verified in Core,
  not Windows.
- Movie: `{base}/movie/{username}/{password}/{stream-id}.{container ?? mp4}`.
- Series episode: `{base}/series/{username}/{password}/{episode-id}.{container ?? mp4}`;
  `XtreamUrl.Episode`; episode `ContainerExtension` from `get_series_info`.
- Catch-up: `XtreamUrl.Timeshift` uses `/timeshift/{user}/{pass}/{durationMinutes}/{yyyy-MM-dd:HH-mm}/{stream-id}.{m3u8|ts}`;
  `start` converted to `ServerTimeZone`; duration `max(1,ceil(end-start minutes))`;
  `CatchupUrl.ForXtream`; `XtreamUrl.TimeshiftPhpAlternate`; `CatchupPreferHls`.
- `XtreamServerTimeZone.ToTimeZone`, source `ServerTimeZone`, provider timezone;
  `TimeZoneInfo.Utc`, `TimeZoneInfo.Local` fallbacks according caller.
- Credentials are embedded in provider request / stream URLs by Xtream itself;
  no actual secrets are printed. `XtreamAccount` comments claim credentials
  stay out of logs / displayed URLs, but actual SQLite + provider URLs are
  considered verified; no secret values are documented.

## Catalog synchronization

### Live

`XtreamCatalogImporter.ImportLiveAsync`:

1. Reads live categories map `category_id→name`.
2. Streams live channels.
3. Skips blank `StreamId`, blank `Name`, duplicate `NativeId`; increments
   `Skipped`.
4. `epgKey=EpgChannelId.Trim()` if nonblank else `Name.Trim()`.
5. `nativeId="{epgKey}#xtream:{streamId}"`.
6. Category name from provider or `Sem categoria`; original trimmed display name.
7. `XtreamUrl.Live(account,streamId,PreferHls)`; `Catchup` from `Archive` or
   `CatchupDays>0`; `CatchupDays` provider `ArchiveDays` if positive else
   request `CatchupDays`, clamped `0..30` in persistence; `CatchupType=xtream`;
   `CatchupSource=null`; `CatchupCorrectionMin=0`; `EpgChannelId`; `DirectSource`.
8. `CatalogImportSession` `replaceExistingChannels=false`; `ON CONFLICT`
   upsert. `request.ReplaceExisting` controls `PruneLiveAsync`.
9. `PruneLiveAsync` if requested removes stale native IDs / categories only
   subject `ShouldPrune`; `ShouldPrune(stored,stale)=stored<=100 || stale <=
   stored*0.5`. Source sessions use `_versionMs`.
10. Source scope `SyncLive`, `SyncMovies`, `SyncSeries`; `SyncScopeChoice`.
    `sync_live` also controls queries and not just fetching.

### Movies

`ImportMoviesAsync` reads VOD category map and `get_vod_streams`; skips blank
`StreamId`; `nativeId="movie:" + streamId`; `VodKind.Movie`; `CategoryName`
provider or `Movies`; `XtreamUrl.Movie`; `PosterUrl=Icon`; `Rating`, `Plot`,
`Added ?? 0`; `ProviderName`. `SqliteVodWriter.UpsertTitleSectionAsync`;
`prune=request.ReplaceExisting`; **not** full replacement; optional
`PruneTitleSectionAsync` shrink protection. `sync_movies` query scope.

### Series

`ImportSeriesAsync` reads series category map and `get_series`; skips blank
`SeriesId`; `nativeId="series:" + seriesId`; `VodKind.Series`; category provider
or `Series`; `Cover`, `Plot`, `Rating`, `Year`, `Added ?? LastModified ?? 0`;
empty `StreamUrl`. `SqliteVodWriter.UpsertTitleSectionAsync`; optional prune;
`InvalidateEpisodeCachesAsync`. Series episodes are intentionally lazy, not
fetched for every show during initial series sync.

### Lazy episodes

`VodLibraryService.ListXtreamEpisodesAsync`:

- Requires `series:` `VodKey.NativeId`, source kind `xtream`, `SyncSeries`,
  source URL / username / password; remote id after `series:`.
- `VodEpisodeMerge.ShouldRefreshEpisodes(cached.Count,syncedAt,nowMs)`.
- `XtreamClient.EpisodesAsync(account,remoteId,ct)`.
- `ConvertXtreamEpisodes`; provider `AirDateMs`, `ImageUrl`, `Title`, `SeasonNumber`,
  `EpisodeNumber`, `Id`, `ContainerExtension`; `XtreamUrl.Episode`; artwork.
- `VodEpisodeMerge.Plan`, `Inserts`, `Updates`, `DeleteIds`, `UpsertEpisodesAsync`,
  `DeleteEpisodesAsync`, `MarkEpisodesSyncedAsync`, `EpisodeOrder.Sort`.
- If cache exists, non-cancellation fetch error returns cached; empty incoming
  returns cached; cancellation propagated. `episodes_synced_at`.

## `SyncScopeChoice`

- `Now`: enabled + fetched initially.
- `Later`: enabled + not fetched initially; `AppServices.ImportXtreamSourceAsync`
  starts background `XtreamCatalogImporter.SyncRemainderAsync` with
  `Live`, `Movies`, `Series` remainder flags; catalog shown when section scope
  isn't `Off`; `SyncRemainderAsync` verifies source kind + account + `AuthOk`;
  failed background tasks log, not rethrow to original caller.
- `Off`: not fetched + hidden via `sync_*`; existing cache not claimed deleted
  on Off; `OffAndLater_DoNotFetchOrPruneExistingCache` test; re-enable can
  request re-sync. Scope turned on triggers resync need in `UpdateSourceDetailsAsync`.
- `SyncRemainderAsync` sets unrequested sections `Off`, keeps requested
  `remainder*` passed by caller; `replaceExisting` from original request.
- `AppServices.ResyncSourceAsync` `removeMissing`; `SourceResyncResult`.

## EPG + catch-up

`AppServices.RefreshXtreamEpgAsync` requires Xtream `Url`, `Username`,
`Password`; `XtreamAccount`; `CatchupPreferHls`; `ServerTimeZone`. Allowed
channel keys from `Channels.ListEpgKeysAsync`. Channel native IDs `key#xtream:id`;
`native.StartsWith("xtream:")`; `streamId`; `key`; `streams.TryAdd`.
No streams returns empty result. For each stream id:

- `ShortEpgAsync(...,50)`, filter `stop <= fromUtc`, `start >= toUtc`,
  build `Programme`, `CatchupUrl`, `CatchupUrl.TimeshiftPhpAlternate`.
- `Programme.ChannelKey=key`, `StartUtc`, `EndUtc`, `Title`, `Description`,
  `CatchupUrl`, `SourceId`.
- Optional `ScheduleAsync` per first attempted stream when `ArchiveGuidePlan.Due`;
  `ArchiveGuidePlan.WindowStart`; `ArchiveGuidePlan.ToStore`; `blockers`;
  `ArchiveGuidePlan.RefetchMs`, `RetryMs`, `DefaultCatchupDays`, `StoreId`;
  source `CatchupDays` or `DefaultCatchupDays`, max seven days; schedule
  failures logged + retry; `ArchiveGuidePlan.FailedAt`.
- `EpgStore.ApplyAsync(source.Id,...)`, optional separate synthetic
  `ArchiveGuidePlan.StoreId(source.Id)` archive batch; `EpgSyncStatus.Synced`,
  `EpgChannels`, `EpgProgrammes`, `EpgLastSyncUtc`.
- `CatchupResolver.Resolve`, `CatchupResolver.LiveId`, `CatchupUrl.ForXtream`;
  `PlayerView.PlayCatchupAsync`, `StepTimeshiftAsync`, `GuideView.OnWatchCatchup`.
- `PlayerView.UpdateCatchupAvailabilityAsync` enables if `Channel.Catchup`,
  `Source.CatchupDays>0`, or source kind `xtream`; actual `PlayCatchupAsync`
  finds current programme and `CatchupResolver.Resolve` can return null.
- `CatchupJumps`, `days=max(source.CatchupDays,channel.CatchupDays,7)`.
- `GuideView` can use `Programme.CatchupUrl`; `MainWindow.OnGuideCatchup`
  passes it as `ResolvedPlayback`, no provider `Referer` / User-Agent in this
  Guide handler.

## Playback headers and proxy

`PlayerView.StartPlaybackCoreAsync` → `MpvPlayer.OpenAsync`. `PlaybackRequest.UserAgent`
and `Referer`, `HttpProxy=AppServices.MpvProxy`, `Speed`, `DrmScheme`; for plain
Xtream `ResolvedPlayback`, verified `StalkerPlaybackUrlResolver.ResolveAsync`
returns stored URL with null UA / Referer, so per-source values are not claimed
to reach mpv for plain Xtream. Xtream API itself uses per-source `UserAgent`.
Playback proxy `ProxyConfig.ToMpvProxy`, app-wide HTTP proxy; no SOCKS. MPV
`user-agent` default `OwnTV/1.0` if request value blank. Recognized non-`None`
DRM schemes are refused in-app; verified `Unknown` naming + external-player
ordering discrepancies apply.

## Persistence

SQLite `sources`, `channels`, `vod_titles`, `vod_episodes`, `vod_metadata`,
`vod_progress`, `vod_favorites`, `vod_history`, `vod_hidden`, `vod_downloads`,
`epg_programmes`, `epg_feeds`, `settings`, `sync_facts`. Provider `Password`,
`Username`, `Url`, `Referer`, `UserAgent`, `PreferHls`, `Catchup*`,
`ServerTimeZone`, `GiveUpMs`. Source-scoped `Sync*`. `F2BackupFacts` Xtream
source backup includes verified `F2XtreamSourceSnapshot` fields; local `.own`
/ local-sync sensitive handling separate. No DRM key material.

## Error handling

- `ArgumentNullException`, `ArgumentException`, `InvalidOperationException`.
- Account rejected `AuthOk=false` → `InvalidOperationException("The Xtream account
  was rejected by the server.")`; missing fields rejected.
- HTTP non-success `HttpRequestException`, including `Xtream request failed with
  {code}` or `busy` for `458` / `509`; `458` / `509` `HlsProbeResult.Busy`.
- JSON `JsonException`; invalid / unexpected shapes handled only according
  `XtreamCatalogParser` verified tolerance. Invalid provider item blank IDs
  skipped in importer.
- `OperationCanceledException`; no silent cancellation-as-empty. Cancellation
  passed from `SettingsView`, `AppServices`, `XtreamClient`, `CatalogWriter`,
  `SqliteVodWriter`, EPG. `SyncRemainderAsync` background uses `CancellationToken.None`.
- **Rollback:** `XtreamCatalogRollback.CaptureAsync`, `RollbackCreatedAsync`,
  `RestoreAsync`, `DiscardAsync`; created source removal; existing source
  restore; `AggregateException` if original import + rollback both fail.
- `onCommitted` failure triggers rollback; `ApplyXtreamSourcePreferencesAsync`
  restores playlist preferences / default where `AppServices` wrapper does so;
  no claim external provider changes can roll back.
- App `SetStatus`, `ShowError`, `AppLogger`, `ServiceErrors`. No secret output.

## Tests

Verified relevant tests:

- `tests/OwnTV.Core.Tests/XtreamCatalogParserTests.cs`.
- `tests/OwnTV.Core.Tests/F2ContractTests.cs`, `F8PlaybackMatrixTests`.
- `tests/OwnTV.Infrastructure.Storage.Tests/XtreamCatalogImporterTests.cs`:
  `SyncScope_*`, `SyncRemainder_*`, `ProviderConfiguration_IsPersisted*`,
  `PasswordWithLeadingAndTrailingSpaces_IsNotTrimmed`,
  `SourceProviderUpdate_PreservesPasswordLeadingAndTrailingSpaces`,
  `ReAdd_UpdatesPasswordWithoutCreatingDuplicate`,
  `FailedAdd_RemovesOnlyCreatedSource_AndLeavesNoPartialCatalog`,
  `FailedReAdd_RestoresSourceProviderScopeAndExistingCatalog`,
  `OffAndLater_DoNotFetchOrPruneExistingCache`.
- `XtreamClientTests`, `XtreamSeriesLazyEpisodesTests`, `XtreamSource*`,
  `VodLibraryLazyEpisodesTests`, `VodEpisode*`, `VodWriterResyncTests`,
  `SourceResyncTests`, `SourceScopeTests`, `PlaylistEditAndPruneTests`,
  `EpgPersistenceTests`, `EpgSourceTests`, `F8PlaybackMatrixTests`.
- Full automated test run result in [Build and Testing](Build-and-Testing.md).

## Upstream comparison

| Behavior | Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|---|
| Source adding | `SourceEditor`, Xtream fields, per-section scope, per-source edit; verified source matching. | `AddSourceForm`, `AddSourcePage`, `SourceKind.XTREAM`, Xtream fields; `SyncScopeChoice`. | Same core source kind + fields in `SettingsView`; `XtreamM3uLink`. | Partially verified | Windows doesn't expose every Core / Mobile add path; fields may differ. | Real provider test; field-by-field parity. |
| Sync | `XtreamSyncer`, `SyncManager`, `SyncContentTypes`, `CatalogSyncScheduler`, `AutoRefresh`; per-category fallback, stable upserts, prune shrink; concurrency `PHASE_CONCURRENCY`. | Core-backed `XtreamSyncer`. | `XtreamCatalogImporter`; per-section; upserts; `Prune*`; `SyncRemainder`. | Partially verified | Windows Xtream sync is simpler; no verified per-category fallback; stable-ID / prune scope differs; scheduling differs. | Compare runtime panel output; inspect historical preservation. |
| EPG / catch-up | `CatchupUrl`, `XtreamClient`, `EpgSyncer`, `EpgPriority`, `ArchiveGuidePlan`, `CatchupResolver`; `Prefer HLS for catch-up`. | Mobile Guide + Player screens; Core. | `ShortEpg`, `Schedule`, `ArchiveGuidePlan`, `CatchupUrl`, `CatchupResolver`, `PlayerView`, `GuideView`. | Partially verified | `GiveUpMs` no verified runtime; `XtreamUrl.Xmltv` no verified auto registration; source-user-agent playback nuance. | Real Xtream archive provider tests. |
| Playback | `XtreamUrl`, libmpv / ExoPlayer Core; stream headers / DRM scheme according Core. | `PlayerScreen`, Core `player-core`. | `XtreamUrl` + `MpvPlayer`; no DRM. | Partially verified | Single mpv; no DRM; external player handoff separate. | Real stream tests. |

## Known limitations

- No real Xtream panel was contacted; provider-specific JSON variants, auth,
  streams, EPG shape, archive, and account restrictions are **Unknown**.
- No real-provider test for `PreferHls`, `CatchupPreferHls`, `ServerTimeZone`,
  `CatchupDays`, `CatchupPreferHls`, `CatchupType`, `Referer`, `UserAgent`,
  `DirectSource`, `GiveUpMs`. `CatchupCorrectionMin` is M3U-only.
- No real DRM stream; all declared DRM schemes are refused in Windows.
- No full upstream comparison for all Xtream fields; see Unknown cells.
- `SourceConnectionTester.TestAsync` returns `Unsupported` for `xtream`, though
  Xtream-specific `IsXtreamAccountAsync` exists. No claim generic Xtream test.
- `GiveUpMs` has no verified consumer; `CatchupCorrectionMin` is M3U not Xtream.
- `XtreamClient` class comment claims credentials are never persisted, but
  inspected `Source`, `CatalogWriter`, SQLite fields prove Xtream credentials
  are persisted; actual persistence takes precedence over stale comment.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for inspected code / tests; Partially verified for real provider behavior.
- [`src/OwnTV.Core/F2/Xtream.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/F2/Xtream.cs) — `XtreamAccount`, `XtreamCategory`, `XtreamLiveStream`, `XtreamVod`, `XtreamSeries`, `XtreamEpisode`, `XtreamScheduleEntry`, `XtreamAccountDetails`, `XtreamUrl`, `XtreamM3uLink`, `XtreamCatalogParser`.
- [`src/OwnTV.Core/F2/Ports.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/F2/Ports.cs) — `XtreamImportRequest`, `XtreamLibraryImportResult`, `IXtreamClient`, `ICatchupResolver`.
- [`src/OwnTV.Infrastructure.Catalog/XtreamClient.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/XtreamClient.cs) — `XtreamClient`, `AccountStatusAsync`, `CategoriesAsync`, `LiveStreamsAsync`, `VodStreamsAsync`, `SeriesAsync`, `EpisodesAsync`, `ScheduleAsync`, `ShortEpgAsync`, `ProbeHlsAsync`, `ReadStreamAsync`, `ArrayAsync`.
- [`src/OwnTV.Infrastructure.Catalog/XtreamCatalogImporter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/XtreamCatalogImporter.cs) — `ImportAsync`, `SyncRemainderAsync`, `ImportLiveAsync`, `ImportMoviesAsync`, `ImportSeriesAsync`, `PruneLiveAsync`, `ShouldPrune`, `FindXtreamSourceIdAsync` caller path, rollback.
- [`src/OwnTV.Infrastructure.Storage/CatalogWriter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/CatalogWriter.cs); `CatalogImportSession`; `SqliteVodWriter`; `SqliteSourceRepository`; `SqliteEpgStore`; `SqliteProgrammeQuery`; `SqliteChannelQuery`; `SqliteVodQuery`.
- [`src/OwnTV.Core/F2/EpgFeeds.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/F2/EpgFeeds.cs) — `CatchupUrl`, `CatchupJumps`, `ArchiveGuidePlan`, `EpgPriority`.
- [`src/OwnTV.Core/F2/CatchupResolver.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/F2/CatchupResolver.cs); [`XtreamCatalogRollback`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/XtreamCatalogRollback.cs).
- [`src/OwnTV.Application/Vod/VodLibraryService.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Application/Vod/VodLibraryService.cs); `VodEpisodeMerge`; `EpisodeOrder`.
- [`src/OwnTV.Desktop.App/AppServices.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/AppServices.cs); `Views/SettingsView.xaml.cs`; `Views/PlayerView.xaml.cs`; `Views/GuideView.xaml.cs`; `Views/MainWindow.xaml.cs`; `StalkerPlaybackUrlResolver`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, tag `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/java/tv/own/owntv/core/parser/XtreamClient.kt`, `XtreamM3uLink.kt`, `core/src/main/java/tv/own/owntv/core/sync/XtreamSyncer.kt`, `core/src/main/java/tv/own/owntv/core/repository/SourceEditor.kt`, `core/src/main/java/tv/own/owntv/core/epg/CatchupUrl.kt`, `core/src/test/java/tv/own/owntv/core/parser/Xtream*`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main/java/tv/own/owntv/mobile/ui/setup/AddSourceForm.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/screens/settings/AddSourcePage.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/player/PlayerScreen.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/screens/guide/GuideViewModel.kt`, `gradle/libs.versions.toml`.

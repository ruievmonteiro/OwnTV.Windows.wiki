# Series

## Purpose

Document verified Series catalog, seasons / episodes, source mappings, lazy
episode loading, metadata, filtering, favorites / history / progress, playback,
ordering, persistence, error recovery, cancellation, tests, upstream comparison,
and limitations at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

`MoviesView`, constructed with `VodKind.Series` as `_seriesView`;
`ShellView.Series`; `OnNavigateSeries`. `MovieDetailView`, `VodTitle.Kind=Series`
(`VodKind.Series=1`); `VodTitle` + `VodKey`; `VodEpisode`; `SeriesKey`.
Source kinds `m3u`, `xtream`, `stalker`. `Movies`, `Series`, `Live`, `Guide`,
`More`. `VodPlaybackRequest`, `MainWindow.OpenVodPlaybackAsync`,
`PlayerView.PlayVodAsync`. No separate `SeriesView` or `SeriesViewModel`
verified.

## Series + episode fields

`VodTitle`: `Key`, `Name`, `CategoryName`, `StreamUrl`, `PosterUrl`, `BackdropUrl`,
`Year`, `Rating`, `DurationSecs`, `Plot`, `GenresJson`, `AddedAtMs`,
`ProviderName`. Series `StreamUrl` often empty. `VodEpisode`: `NativeId`,
`SeriesKey`, `SeasonNumber`, `EpisodeNumber`, `Name`, `StreamUrl`, `StillUrl`,
`Plot`, `DurationSecs`, `AirDate`. `VodKey.Value`, `VodKey.SourceId`,
`VodKey.NativeId`. `VodProgress`, `VodMetadata`. `VodEpisodeMerge`,
`EpisodeOrder`. No separate `Season` table; verified SQLite `vod_episodes`
stores `season_number` + `episode_number`, not Core upstream `SeasonEntity`
which is upstream-only verified. No `Seasons` property on `VodTitle`.

## Catalog import

### M3U series

`M3uVodCollector.IsVodEntry`, `IsSeries`, `MatchEpisode`, `Collect`. Per-episode
M3U entries grouped into shows. `SeasonEpisodePattern`, `SeasonWordsPattern`,
`SeasonAltPattern`; patterns verified `S01E05`, `S1E5`, `Season N Episode N`,
`Season N Ep N`, `1x05`, separators / punctuation; `SeasonNumber`, `EpisodeNumber`.
Unmatched series episodes season `1`, episode numbers in encountered order per
series. Show name extracted or full title. Series `native_id="series:" + StableHash(showName)`;
episode `NativeId="e:" + StableHash(entry.Url)`. Series id / episode id stable
SHA256 first 10 bytes lowercase hex. Category; `StillUrl` receives
`entry.LogoUrl` (`tvg-logo`) when present; no year / rating / plot / air date in
shown M3U episode construction. `M3uPlaylistImporter.ImportAllAsync`;
`PruneMissingVod`.
`SqliteVodWriter.UpsertSourceAsync`. `SqliteVodWriter.PruneAsync` removes stale
episodes for series stale titles / incoming matching series when requested;
no claim unconditional preservation in every `PruneMissing=false` test across
all providers. `SqliteVodWriter.PruneAsync` verified.

### Xtream series

`XtreamCatalogImporter.ImportSeriesAsync`, `get_series_categories`, `get_series`.
`native_id="series:" + seriesId`. `CategoryName`, `Name`, `Cover`, `Plot`,
`Rating`, `Year`, `Added ?? LastModified`, `ProviderName`. Series `StreamUrl`
empty. `SyncSeries`, `SyncScopeChoice`. `UpsertTitleSectionAsync kind=Series`;
`PruneTitleSectionAsync`; `InvalidateEpisodeCachesAsync`. **Initial series
sync doesn't fetch episodes.**

`VodLibraryService.ListXtreamEpisodesAsync`, `XtreamClient.EpisodesAsync`,
`get_series_info`, `XtreamEpisode`, `XtreamCatalogParser.Episodes`. Provider
`Id`, `SeasonNumber`, `EpisodeNumber`, `Title`, `ContainerExtension`, `AirDateMs`,
`ImageUrl`. Conversion `ConvertXtreamEpisodes`, `XtreamUrl.Episode`,
`XtreamUrl.PathSegment`, series artwork, `StillUrl`, `Plot`, `DurationSecs`,
`AirDate`. Xtream episode number fallbacks in `XtreamCatalogParser`, blank
episode number handling verified test `Episodes_Reads*BlankEpisodeNumbers`;
no invented season default beyond verified `XtreamCatalogParser`. `VodEpisodeMerge`.
Provider episode IDs `remote id`, `NativeId`, `SeriesKey`. `VodEpisode.NativeId`
unique inside series, not globally. `VodKey` `series:`. `VodEpisodeMerge.Plan`.
Xtream series episode cache freshness `VodEpisodeMerge.ShouldRefreshEpisodes`.
Cached episodes returned if refresh fails + cache exists; incoming empty returns
cached; `OperationCanceledException` propagated. `SyncSeries` false returns
cached. `Source.SyncSeries`, `VodFilter`, `KidsOnly`, `Category`, `Search`.
`MoviesView`, `MovieDetailView`, `Series`, `Movies`. `VodPlaybackSnapshot`.
Source `VodProgress`. `VodTitle`. `VodCategoryInfo`.

### Stalker series

`StalkerVodSource`, `StalkerVodParser`, `StalkerVodImporter`. `get_categories`
type `series`, `get_ordered_list`, `get_series_info`, `get_vod_info`,
`create_link`. `s:` series key (`s:{id}`); `m:` movie key. `SeriesKey`.
Series title + episodes lazy. `ListAllAsync` returns no episodes; `VodCatalogBatch`.
`ListEpisodesAsync`, `StalkerVodSource.ListEpisodesAsync`, `ParseInfo`;
`VodEpisode`. `StalkerVodSource` type `series` `get_series_info`, fallback type
`vod` `get_vod_info`; shows filed among films. `StalkerVodImporter`
`includeSeries`, `includeMovies`, `PruneMissing`. `SyncScopeChoice`. Source
`SyncSeries`. `EpisodeOrder`. `StalkerVod` + `VodPlaybackUrlResolver`;
`stalkervod:`. Stalker series command candidates + `FallbackCmd`, `CmdCandidates`;
`VodPlaybackUrlResolver.ResolveAsync` tries VOD + series `create_link` in
verified `StalkerVodSource.ResolveStreamUrlAsync`. No claim episode command
is directly playable without `create_link`. No DRM.

## Query + display

`VodLibraryService.LoadPageAsync` kind `VodKind.Series`; `VodFilter`; `VodSort`;
`VodCategoryKeys`; `VodCategoryInfo`. `Category`, `Search`, `Sort`, `Offset`,
`Limit`, `ProfileId`, `UnlockedCategories`, `KidsOnly`. `SqliteVodQuery`.
`sync_series`, `kind=1`. `CategoryVisibility`, `VodCategoryVisibility`,
`sources.categoryRegex`, `sources.showHiddenCategories`, `VodLockedCategories`,
`PinGate`, `VodPin`, `PinPrompt`. `vod_favorites`, `vod_history`, `vod_hidden`,
`vod_progress`, per-profile. `AdultCategoryClassifier`. Favorites `__favorites__`;
History `__history__`. `EpisodeOrder.Sort`, `EpisodeOrder`, `VodEpisodeMerge`.
`SqliteVodQuery.GetEpisodeAsync`, `ListEpisodesAsync`, `GetEpisodesSyncedAtAsync`.
`VodEpisode.SeasonNumber`, `EpisodeNumber`, `Name`, `AirDate`, `StillUrl`,
`DurationSecs`. `MovieDetailView`. `VodArtwork`, `HeroImageLoader`.
No claim all providers populate season poster / air date / duration / plot /
genre / rating / cast. `VodMetadata`, `TmdbVod`, `TmdbVodClient`,
`MetadataSource`, `VodLibraryService.ApplyMetadata`, `VodLibraryStore`.
`MoviesView` uses series-specific instance; no `SeriesView`. `MoviesView` `VodKind`
switch, `_kind`. `MoviesView.RefreshAsync`. `CatalogChanged`.

## Playback

Episode `StreamUrl`, `VodEpisode`, `VodKey`. `VodPlaybackUrlResolver`,
`VodPlaybackUrlResolver.ResolveAsync`, `PlayerView.PlayVodAsync`,
`MainWindow.OpenVodPlaybackAsync`. `PlaybackRequest`, `IsLive=false`,
`Title`, `StartPositionSeconds`, `Speed`, `DrmScheme`, `UserAgent`, `Referer`,
`HttpProxy`. `MpvPlayer`. `VodProgress.ItemKey`. `MoviesView` episode playback uses
`itemKey = series.Key.Value + ":" + episode.NativeId`; `VodPlaybackSnapshot`.
`ReportVodProgress`.
Episode progress / history + resume + start-over in upstream Mobile verified;
Windows `_vodStartSeconds`, `_resume`, `_persistChoices`; no claim
interactive resume-or-start-over prompt in inspected `PlayerView`. `EpisodeOrder`.
Next / previous episode in upstream Mobile verified; `PlayerView._vodNext`,
`AutoReloadAsync`. `MoviesView.FindNextEpisodeAsync`, `EpisodeOrder`, and
`MoviesView.PlayEpisodeAsync` supplies next playback in verified callers. **No claim `PlayerView` itself discovers next
episode; caller `_vodNext` supplies it.** `PlayVodAsync.next`. `VodLibraryService`.
No DRM. Optional external player only URL. `VodDownloadService` separate;
episode downloads only if caller uses verified download APIs. No claim offline.

## Persistence

SQLite `vod_titles`, `vod_episodes`, `vod_metadata`, `vod_favorites`,
`vod_history`, `vod_hidden`, `vod_progress`, `vod_downloads`, `sources`,
`settings`. `kind=1`. `vod_titles.episodes_synced_at`, `vod_episodes.sort_key`
`SeasonNumber.ToString("D4") + "." + EpisodeNumber.ToString("D4")`;
`name_search`, `sort_key`. `SqliteVodWriter`, `SqliteVodQuery`, `CatalogWriter`.
Source matching + stable source IDs. `CatalogWriter.DeleteSourceAsync`,
`SqliteVodWriter.DeleteSourceAsync`, `AppServices.DeleteSourceAsync`. Per-profile
facts retention per verified `CatalogWriter`. No `seasons` table. No secrets.

## Error handling + cancellation

`ArgumentException`, `ArgumentNullException`, `InvalidOperationException`,
`FormatException`, `HttpRequestException`, `JsonException`, `SqliteException`,
`OperationCanceledException`. Invalid `VodKey`, no source, no series id,
provider failure, malformed provider episode data, DB transaction failure,
artwork / metadata failure. `StalkerVodParser.ParseInfo` returns empty on
blank / unparseable in verified path; `VodLibraryService` returns cached /
empty according cache + verified rules. `StalkerVodSource.ListEpisodesAsync`
returns empty if both info attempts fail non-cancellation. No claim all invalid
provider rows fail entire source unless verified. `VodEpisodeMerge` `Inserts`,
`Updates`, `DeleteIds`, `UpsertEpisodesAsync`, `DeleteEpisodesAsync`,
`MarkEpisodesSyncedAsync`. Source import rollback + VOD transaction. `Catalog*`.
Cancellation propagated; no cancellation-as-empty. Background `SyncRemainder` /
`SyncStalkerSourceScopeAsync` log background errors, original caller isn't
rethrown. `AppLogger`, `SetStatus`, `OnVodStatus`, `ShowError`. No secrets.

## Tests

`XtreamSeriesLazyEpisodesTests`, `XtreamCatalogParserTests`, `XtreamClientTests`,
`XtreamCatalogImporterTests`, `VodLibraryLazyEpisodesTests`, `VodWriterResyncTests`,
`VodLibraryPagingTests`, `VodMetadataBatchTests`, `VodCategoryFilterTests`,
`VodPinTests`, `VodKidsFilterTests`, `KidsChannelQueryTests`. `M3uVodTests`:
`MatchEpisode`, tagged episodes, untagged episode, `S01E`, `Season`, `1x`,
series grouping. `StalkerVodTests`, `StalkerVodSource` tests;
`StalkerCatalogImporterTests`, `StalkerSourceUnificationTests`. `EpisodeOrder`
tests + `VodEpisodeMerge`. `SourceScopeTests`, `SourceResyncTests`,
`PlaylistEditAndPruneTests`, `VodDownloadServiceTests`, `F8PlaybackMatrixTests`.
Only actual committed test names / inspected test content claimed; full suite
passed in actual run; no real provider / rendered test. Full suite result
[Build and Testing](Build-and-Testing.md).

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `SeriesEntity`, `EpisodeEntity`, `SeasonEntity`, `MovieEntity`, `SeriesSyncer`, `XtreamSyncer.syncSeries`, `M3uSyncer`, `StalkerSyncer`, `EpisodeOrder`, `VodEpisodeMerge`. | `Series`, `MovieDetail`, `Episode`, `Season`, `PlayerScreen`, episode order, resume / restart, next / previous, favorites / progress; Core. | `VodTitle`, `VodEpisode`, `SqliteVod*`, `MoviesView`, `PlayerView`, `VodEpisodeMerge`. | Partially verified | No separate `Season` table; `Season` upstream; provider field + episode reconstruction differences; no claim full parity; resume-or-start-over + next episode depend caller. | Real provider + rendered + episode order test. |
| Source type | Xtream `get_series` + lazy `get_series_info`; M3U; Stalker. | Same + verified source mappings. | Partially verified | Native key schemes + provider `is_series` + M3U inference + `Catchup*` differ. | Provider samples. |
| Scheduling | `CatalogSyncScheduler`, `AutoRefresh`, `CatalogBackfill`. | `SyncScope`, startup + provider sync. | Partially verified | Scheduling differences. | Long-running test. |

## Known limitations

- No real Series provider, season / episode run, rendered `MoviesView`, real
  artwork, metadata, download, playback, profile, PIN, or offline test.
- No separate `Season` table; no claim season poster / overview / air date /
  episode `air_date`, `StillUrl`, `DurationSecs`, `Plot`, `GenresJson`, or
  provider extras are populated by every provider.
- Explicit `live` M3U doesn't suppress contradictory explicit VOD / series
  tags; it blocks only untagged progressive classification. Source-comment scope
  is verified in [M3U Integration](M3U-Integration.md).
- No claim interactive resume-or-start-over prompt, previous-episode callback
  in `PlayerView`, cloud sync, DRM, or external-player header forwarding.
  `MoviesView.FindNextEpisodeAsync` + `PlayEpisodeAsync` implement verified
  next-episode supply; `PlayerView` receives `_vodNext`.
- No full upstream `SeasonEntity` / `EpisodeEntity` mapping or auto matching.
- `Source.SyncSeries`, `SyncMovies`, `SyncScopeChoice`, `removeMissing`,
  `Prune*`, `episodes_synced_at`, `EpisodesSyncedAt` details provider-specific.
- No accidental placeholders: pages are created only with verified source
  evidence; this page doesn't imply unseen `SeriesView`.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named source / tests; Partially verified for provider runtime.
- `src/OwnTV.Core/Domain/Vod.cs`; `EpisodeOrder.cs`; `VodEpisodeMerge.cs`;
  `src/OwnTV.Core/Ports/VodPorts.cs`; `SyncScopeChoice.cs`.
- `src/OwnTV.Infrastructure.Catalog/{M3uPlaylistParser,M3uVodCollector,M3uPlaylistImporter,XtreamCatalogImporter,StalkerVodSource,StalkerVodParser,StalkerVodImporter}.cs`.
- `src/OwnTV.Core/F2/Xtream.cs`; `XtreamCatalogParser`.
- `src/OwnTV.Infrastructure.Storage/{SqliteVodQuery,SqliteVodWriter,SqliteVodLibraryStore,SqliteCategoryQuery,CatalogWriter}.cs`;
  `src/OwnTV.Infrastructure.Storage/Migrations.cs`.
- `src/OwnTV.Application/Vod/{VodLibraryService,VodDownloadService}.cs`.
- `src/OwnTV.Desktop.App/VodPlaybackUrlResolver.cs`;
  `Views/{MoviesView,MovieDetailView,MainWindow,PlayerView,MoreView}.*`.
- `src/OwnTV.Infrastructure.Catalog/TmdbVodClient.cs`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `SeriesEntity`, `EpisodeEntity`, `SeasonEntity`, `XtreamSyncer`, `M3uSyncer`, `StalkerSyncer`, `EpisodeOrder`, `VodEpisodeMerge`, tests.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `README.md`, Series / `MovieDetail`, `PlayerScreen`, `PlayerSourcesSheet`, episode order, resume, next / previous.

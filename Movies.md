# Movies

## Purpose

Document verified Movies catalog, sources, query, details, artwork, metadata,
favorites / hidden / history / progress, PIN filters, playback, downloads,
source scope, persistence, error handling, cancellation, tests, upstream
comparison, and limitations at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

`MoviesView`, shared `MovieDetailView`, `MoviesView(VodKind.Movie)` constructed
as `_moviesView`; `ShellView.Movies`; `OnNavigateMovies`. `VodTitle.Kind=Movie`
(`VodKind.Movie=0`); `VodTitle` + `VodKey`. `VodCard`. `Movies`, `Series`,
`Live`, `Guide`, `More`, `Downloads`. `VodPlaybackRequest`,
`MainWindow.OpenVodPlaybackAsync`, `PlayerView.PlayVodAsync`. No separate
`MoviesViewModel` verified.

## Catalog import

### M3U

`M3uVodCollector.IsVodEntry`, `M3uEntry.IsVod`; movie classification verified;
`m:` stable hashes; `Movie`, `Movies`; category; `PosterUrl`; no provider
year / rating / plot metadata in shown M3U movie construction; provider
artwork from `tvg-logo`. `M3uPlaylistImporter.ImportAllAsync`. Source kind
`m3u`. Re-sync + `PruneMissingVod`. **Explicit `live`** `type` / `tvg-type`
blocks untagged progressive classification unless contradictory VOD / series
tags are present; see [M3U Integration](M3U-Integration).

### Xtream

`XtreamCatalogImporter.ImportMoviesAsync`, `get_vod_categories`, `get_vod_streams`;
`native_id="movie:" + streamId`; `XtreamUrl.Movie`; `ContainerExtension`;
provider `Icon`, `Rating`, `Plot`, `Added`, `CategoryName`, `Name`; `PosterUrl`;
no backdrop in initial movie import; `ProviderName`. `SyncMovies`, `SyncScopeChoice`.
`Source.SyncMovies`, `sync_movies`. `XtreamCatalogImporter` `PruneTitleSectionAsync`;
`VodKind.Movie`. `VodMetadata` can enrich but doesn't replace catalog fields
unless `VodLibraryService.ApplyMetadata`. Series separate. Lazy episodes not
relevant to Movies.

### Stalker

`StalkerVodSource` VOD category `get_categories` type `vod`, `get_ordered_list`,
`get_vod_info`, `create_link`; `m:` movie key; `stalkervod:`; `StalkerVodImporter`
`includeMovies`; `VodKind.Movie`; `is_series` movie filed among films can be
reclassified to Series according verified parser; verify portal. Source
`SyncMovies`. `stalkervod:` `VodPlaybackUrlResolver`. `VodTitle.PosterUrl`,
`BackdropUrl`, `Year`, `Rating`, `DurationSecs`, `Plot`, `GenresJson`,
`AddedAtMs`. No claim every Stalker portal provides every field.

### Source scope + re-sync

`SyncScopeChoice.Now`, `Later`, `Off`; `AppServices.ResyncSourceAsync removeMissing`;
`removeMissing`; `Prune*`; `removeMissing=true`; `Source.SyncMovies`. `Off`
not fetched / shown; cache not claimed deleted. `SyncRemainderAsync` Xtream
`Movies`; `SyncStalkerSourceScopeAsync`; `PlaylistRefresh`. `CatalogChanged`;
`QueueTrendingRefresh`.

## Query + library view

`VodLibraryService`, `VodFilter`, `VodSort`, `VodCategoryInfo`, `VodCategoryKeys`,
`VodSpecialCategory`. `LoadPageAsync`, `LoadCoreAsync`, `LoadAsync`, `CountAsync`,
`ListCategoriesAsync`, `ListAsync`, `GetAsync`, `MoreInCategoryAsync`,
`DefaultPageSize=120`, `Limit`, `Offset`, `Total`. `MoviesView.PageSize`,
`Category`, `Search`, `Sort`, `Grid`, `List`, `Poster`, `Breadcrumb`,
`CategoryItem`, `VodCard`, `_cards`, `_posterRows`, `_titles`. `VodSort.Provider`,
`Name`, `Rating`, `Added`. Category `All`, `Favorites`, `History`, `__favorites__`,
`__history__`. `VodCategoryKeys`. Search `name_search`, `CatalogText`:
All-categories search is FTS4 (`movies_fts`, `VodFilter.GlobalSearch`)
since W8-3, category / Favorites / History keep folded LIKE substring
(literal-escaped since W8-4) — see
[Global VOD search (FTS4) and LIKE escaping](Catalog-and-Synchronization#global-vod-search-fts4-and-like-escaping).
`SortKey`.
`CategoryVisibility`, `VodCategoryVisibility`, `sources.categoryRegex`,
`sources.showHiddenCategories`. `VodLockedCategories`, `UnlockedCategories`,
`Locked`, `PinGate`, `VodPin`, `PinPrompt`, `KidsOnly`, `AdultCategoryClassifier`.
`ProfileId`, `CurrentProfile`. `SqliteVodQuery`, `SqliteVodLibraryStore`.
`MetadataSource`, `VodMetadata`, `TmdbVod`, `TmdbVodClient`, `HomeLibrary`.
`SqliteTrendingStore`, `TrendingService`. No claim provider metadata is always
complete; `MetadataSource=off`, `provider`, `tmdb` verified setting values.

## Details + artwork

`MovieDetailView`, `MovieDetail`, `MoviesView`. Title, category, provider,
poster, backdrop, year, rating, duration, plot, genres, added, metadata,
trailer `TrailerKey`, cast `CastJson`, artwork `VodArtwork`, `HeroImageLoader`,
`ChannelLogo`, `VodArtwork`. `VodTitle.PosterUrl`, `BackdropUrl`,
`VodMetadata.TitleArtUrl`, `BackdropUrl`, `LogoUrl`, `Overview`, `CastJson`,
`GenresJson`, `Rating`, `Year`, `TmdbId`. `ITmdbVodClient.FindAsync`;
`TmdbVodClient`, `TmdbVodClient.FindAsync`, `VodLibraryStore.GetMetadataAsync`,
`VodLibraryStore.SaveMetadataAsync` where implemented; `VodLibraryService.ApplyMetadata`.
Provider artwork vs TMDB enrichment; `metadata_source`, `metadata_language`.
No invented external API key / private URL. No claim TMDB lookup is required
for playback. `Trending`, `Home` hero may reuse `VodTitle`, not proof `Movies`
shows every home field. `ToDo` `HeroVersions` pertains Home, not Movies;
`HeroVersions` not implemented.

## Playback

`MoviesView.PlaybackRequested`, `MainWindow.OnVodPlaybackRequested`,
`MainWindow.OpenVodPlaybackAsync`, `PlayerView.PlayVodAsync`. `ResolvedPlayback`;
`VodPlaybackUrlResolver`, `IPlaybackUrlResolver`, `IVodPlaybackResolver`.
Movie `StreamUrl`; provider-specific `XtreamUrl.Movie`, M3U direct,
`stalkervod:`. `PlaybackRequest`, `IsLive=false`, `Title`, `StartPositionSeconds`,
`Speed`, `DrmScheme`, `UserAgent`, `Referer`, `HttpProxy`. `MpvPlayer`
refuses recognized non-`None` `DrmScheme` values; verified `Unknown` naming +
external-player ordering discrepancies apply. `PlayerView` VOD; `MpvPlayer`.
`PlayerView`
`_vodMode`, `_vodItemKey`, `_vodStartSeconds`, `_vodProgress`, `_vodNext`,
`_resume`, `_persistChoices`. `VodPlaybackSnapshot`. Optional external
player; no DRM fallback.

### Resume + progress + history

`VodProgress`, `vod_progress`, `PositionMs`, `DurationMs`, `UpdatedAtMs`,
`ItemKey`, `ProfileId`. `VodPlaybackSnapshot`; `ReportVodProgress`; `VodProgress`
reporting; `VodLibraryService`, `SqliteVodLibraryStore`. `vod_history`,
`watched_at_ms`, `vod_favorites`, `added_at_ms`, `vod_hidden`. `MoviesView`
per-title
favorites + downloads + locked categories + history; `MoreLeafView`. `Profile`.
`VodProgress` start `_vodStartSeconds`, `start = _vodStartSeconds if _resume`;
`AutoReloadAsync`, `EndReached`, `ReportVodProgress`. `Movie` progress key =
`VodKey.Value`. No claim cross-device progress unless Local Sync verified.
Resume vs start-over prompt in upstream Mobile verified; Windows resume logic
shown uses saved position when `_resume`, doesn't claim interactive
resume/start-over prompt in inspected `PlayerView`.

## Downloads

`VodDownloadService`, `VodDownload`, `VodDownloadState`, `SqliteVodDownloadStore`,
`vod_downloads`, `DownloadsDirectory`, `DownloadsView`, `OnNavigateDownloads`.
`EnqueueAsync`, `Pause`, `Resume`, `Retry`, `Cancel`, `Remove`, `Delete` only
where implemented; no exact method names invented. `VodDownloadState.Queued`,
`Downloading`, `Paused`, `Completed`, `Failed`. `BytesDone`, `BytesTotal`,
`SpeedBytesPerSec`, `EtaSeconds`, `Connections`, `Provider`, `Error`, `TargetPath`.
`AppServices.DownloadsDirectory`, `VodDownloadService.MaxConnectionsPerDownload`,
`VodDownloadService.DefaultProviderCap`, `VodDownloadService.WifiOnly`,
`VodDownloadService.IsMeteredConnection`. In application composition, `AppServices.VodDownload`
is the `VodDownloadService` instance; `VodDownload` separately denotes the
download record.
`VodDownloadService` downloads `VodDownload.Url` stored / resolved according
actual caller; no claim Stalker single-use `create_link` is resolved at enqueue
unless caller did. No offline playback test.

## Persistence

SQLite `vod_titles`, `vod_metadata`, `vod_favorites`, `vod_history`, `vod_hidden`,
`vod_progress`, `vod_downloads`, `vod_locked_categories`, `sync_facts`,
`sources`, `settings`. `kind=0`.
`SqliteVodWriter`, `SqliteVodQuery`, `SqliteVodLibraryStore`. `CatalogWriter`.
No DRM key. `VodTitle.StreamUrl`, `PosterUrl`, `BackdropUrl`, `VodMetadata`.
Provider fields in Source. `VodKey`; `native_id`; `source_id`. No secrets.
`CatalogWriter.DeleteSourceAsync`, `SqliteVodWriter.DeleteSourceAsync`,
`AppServices.DeleteSourceAsync`; per-profile facts retention per verified source.

## Error handling + cancellation

- `ArgumentException`, `ArgumentNullException`, `InvalidOperationException`,
  `FormatException`, `HttpRequestException`, `JsonException`, `SqliteException`,
  `OperationCanceledException`. Invalid `VodKey`, no source, invalid stream,
  provider failure, artwork failure, metadata failure, download failure.
- Provider-specific rollback / warning / cached fallback. `VodDownload` `Error`;
  `VodImportResult.Warnings`; source import rollback.
- Artwork / metadata / TheIntroDB optional failures don't stop playback in
  verified callers; provider stream failure still shown. No blanket swallow.
- `CancellationToken`; `CancellationTokenSource`; `PlaybackGeneration`;
  `_playbackGeneration`; `_reload`; `_epgLoad`. No cancellation-as-success.
- `AppLogger`, `SetStatus`, `OnVodStatus`, `ShowError`, `ServiceErrors`,
  `MessageBox`. No private content output.

## Tests

`M3uVodTests`, `M3uPhase3Tests`, `XtreamCatalogImporterTests`, `XtreamClientTests`,
`XtreamSeriesLazyEpisodesTests`, `StalkerVodTests`, `StalkerCatalogImporterTests`,
`VodWriterResyncTests`, `VodLibraryPagingTests`, `VodLibraryLazyEpisodesTests`
Series-specific but shared writer; `VodMetadataBatchTests`, `VodCategoryFilterTests`,
`VodCategoryFilter`, `VodPinTests`, `VodKidsFilterTests`, `KidsChannelQueryTests`,
`VodDownloadPersistenceTests`, `VodDownloadServiceTests`, `PlaylistEditAndPruneTests`,
`SourceScopeTests`, `SourceResyncTests`, `ProfileManagerTests`, `F8PlaybackMatrixTests`.
No rendered `MoviesView`, real provider, real artwork, real download, real
playback, or profile lock test run. Full automated suite passed in actual run;
see [Build and Testing](Build-and-Testing).

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `MovieEntity`, `Vod*`, provider artwork / metadata, profiles, favorites / history / progress, downloads, sync; `M3uVod*`; `XtreamSyncer.syncMovies`. | `Movies`, `MovieDetail`, search / categories / sorting / grid/list, favorites / downloads / resume; Core. | `MoviesView`, `MovieDetailView`, `VodLibraryService`, `SqliteVod*`, `VodDownload`. | Partially verified | Feature depth + metadata + scheduling + provider native keys + download state details differ; no complete parity. | Real provider + rendered + download test. |
| Source types | M3U, Xtream, Stalker; per-source scope. | Same. | Same verified. | Field population provider-specific. | Sample corpus. |
| Playback | Core `VodEngineStore`, dual playback; DRM scheme according Core; `PlayerScreen`. | Mobile dual playback + downloads. | Single mpv; no DRM. | No ExoPlayer; no DRM; external player handoff; source header nuance. | Real stream test. |

## Known limitations

- No real Movie provider, artwork, metadata, download, playback, rendered UI,
  profile, PIN, cache expiry, or scheduler test. Full automated suite only.
- No claim all provider fields, tags, classifications, series reclassification,
  release year / rating / duration / plot / genres, catch-up, DRM, or stream
  headers are populated.
- No claim interactive resume-or-restart prompt, cloud sync, offline playback,
  external-player header forwarding, DRM, or `HeroVersions` implemented.
- `GiveUpMs`, `Catchup*`, `Source.UserAgent`, `Source.Referer`, `Referer`,
  `UserAgent`, `PreferHls`, `ServerTimeZone`, `SyncLive`, `SyncSeries` are
  not Movie-specific claims; only verified query / provider paths.
- `SqliteVodWriter` has `vod_episodes` but Movies doesn't use it; no claim
  movie episodes.
- `Source.SyncMovies=false`, `Off`, `Later`, `Now`, `removeMissing`, cache
  and prune details require provider-specific inspection.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named source / tests; Partially verified for real provider runtime.
- `src/OwnTV.Core/Domain/Vod.cs`; `Domain.cs`; `src/OwnTV.Core/Ports/VodPorts.cs`;
  `src/OwnTV.Core/Ports/ChannelFavorites.cs`; `src/OwnTV.Core/Playback/DrmPolicy.cs`.
- `src/OwnTV.Infrastructure.Catalog/{M3uPlaylistParser,M3uVodCollector,M3uPlaylistImporter,XtreamCatalogImporter,StalkerVodSource,StalkerVodParser,StalkerVodImporter}.cs`.
- `src/OwnTV.Infrastructure.Storage/{SqliteVodQuery,SqliteVodWriter,SqliteVodLibraryStore,SqliteVodDownloadStore,SqliteCategoryQuery,CatalogWriter}.cs`;
  `src/OwnTV.Application/Vod/{VodLibraryService,VodDownloadService,HomeLibraryService,TrendingService}.cs`.
- `src/OwnTV.Desktop.App/{VodPlaybackUrlResolver,StalkerPlaybackUrlResolver}.cs`;
  `Views/{MoviesView,MovieDetailView,MainWindow,PlayerView,DownloadsView,MoreLeafView}.*`.
- `src/OwnTV.Infrastructure.Catalog/TmdbVodClient.cs`; `src/OwnTV.Application/Playback/TheIntroDbClient.cs`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `MovieEntity`, `VOD`, `M3uVod*`, `XtreamSyncer`, `StalkerSyncer`, `VodDownload`, playback.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `README.md`, Movies / `MovieDetail` screens, `PlayerScreen`, `Downloads`, `AddSourceForm`, `gradle/libs.versions.toml`.

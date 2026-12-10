# M3U Integration

## Purpose

Document verified M3U/M3U8 source creation, parser support, Live TV / VOD /
series import, EPG registration, catch-up, persistence, re-sync, rollback,
playback, cancellation, tests, upstream differences, and limitations at
OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

Source kind `m3u`, `M3uPlaylistImporter.Kind="m3u"`. M3U and M3U8 use same
streaming UTF-8 parser; `StreamReader` `UTF8Encoding(encoderShouldEmitUTF8Identifier:false)`
with byte-order-mark detection; blank lines ignored; lines trimmed; comments /
directives processed case-insensitively where implemented. Playlist is not
loaded entirely into memory; `PlaylistImportRequest.Content` or `FilePath`;
`PlaylistImportProgress`, `PlaylistImportResult`, `M3uLibraryImportResult`,
`VodImportResult`. One playlist is one source; Live TV + Movies + Series share
`source_id`. `ImportAllAsync`, not only `ImportAsync`, routes VOD.

## Source creation

### AppServices / SettingsView

`SettingsView.AddPlaylistAsync kind="m3u"` accepts origin URL or local file;
Windows file picker filter `*.m3u;*.m3u8`, all files; `.m3u`, `.m3u8`. Optional
User-Agent, Referer, `CatchupPreferHls`, `EpgUrl`, `PlaylistRefresh`, default
source; `ImportPlaylistAsync(sourceName,origin,userAgent,referer,
catchupPreferHls,epgUrl,progress,ct)`. Source name fallback localized default;
origin trimmed; optional `EpgUrl` absolute HTTP(S); Xtream `get.php` detection
can convert an M3U-form Xtream link to Xtream import; see
[Xtream Integration](Xtream-Integration.md). `XtreamM3uLink.Parse`, prefer HLS,
`Xtream.IsXtreamAccountAsync`. `PlaylistPreferencesStore.SetRefreshAsync`,
`SetDefaultSourceAsync`.

### Local vs remote

`AppServices.ImportPlaylistAsync` requires sourceName + origin. `LocalPlaylistPath`
resolves plain paths and `file://` URIs; `File.Exists`. Remote requires absolute
URI scheme `http` or `https`. Remote `GetPlaylistResponseAsync` GET;
`ResponseHeadersRead`; `EnsureSuccessStatusCode`; optional User-Agent; `Referer`
is persisted but remote playlist download shown does not add Referer header.

For local AppServices imports, `FilePath=localPath`, `SourceUrl=null`,
`Content=null`; `M3uPlaylistImporter` sets `ImportOrigin=localPath`. App-added
local sources can therefore have `sources.url=null`; `sources.import_origin`
holds the re-sync path. `Source.Url` isn't claimed always populated. For remote
AppServices imports, `SourceUrl=uri.AbsoluteUri`, `Content=stream`,
`FilePath=null`; `M3uPlaylistImporter` sets `ImportOrigin=uri.AbsoluteUri`. The
trimmed original `origin` is used to discover the URI; `ImportOrigin` isn't a
separate raw `origin` argument. Other API callers may supply `Content`,
`FilePath`, or `SourceUrl` independently. `Content` remote / other API;
`FilePath` local. Other origin kinds throw `InvalidOperationException`.
`M3uPlaylistImporter.ImportAsync` and `ImportAllAsync` reject requests where
neither Content nor FilePath is provided.

### Source matching and provider configuration

`CatalogWriter.EnsureSourceWithStatusAsync`; `CatalogSourceDescriptor`; kind
`m3u`; `PreserveProviderConfig=true`; User-Agent / Referer / `CatchupPreferHls`
supplied to new source but verified `PreserveProviderConfig` prevents
re-import from overwriting existing provider configuration; source `Name`,
`Url`, `ImportOrigin`, `updated_at_ms`, `Origin`, `UserAgent`, `Referer`,
`Password` not all uniformly changed on re-import. `CatalogWriter` matching:
`kind` + `url` + `username` + optional name for null URL; source ID. `M3uSources.RepairAsync`
repairs legacy source split; `LegacySourceMerge`; `M3uSources.MergeLegacyAsync`
where verified. `UniqueNameAsync`. `Source.SyncLive`, `SyncMovies`, `SyncSeries`
for source query scope; explicitly saved scope isn't reset. `UpdateSourceDetailsAsync`
edits name / origin / MAC not relevant / UA / Referer / Xtream-only fields
conditionally; inspect `AppServices` before assuming M3U provider fields are
editable. `CatchupPreferHls`, `CatchupDays`, `CatchupCorrectionMin`,
`CatchupType`, `CatchupSource` are channel data, not all source-editor fields.

## M3U grammar verified

### `EXTINF`

`M3uPlaylistParser.ParseAsync`, `ParseExtInf`, `FindNameSeparator`. `#EXTINF:`
payload; optional duration; attributes matching `([A-Za-z0-9_.-]+)="([^"]*)"`;
comma separator ignores commas inside quotes; name HTML-decoded; name fallback
`tvg-name`, then URL tail; `FallbackName`; pending entry must precede URL;
`#EXTGRP` can supply / override group; `#EXTM3U` header. Unknown comments,
`#EXTVLCOPT`, `#EXT-X-*`, unrelated Kodi properties, orphan URLs, empty pending
entries skipped. Kodi `#KODIPROP:` `inputstream.adaptive.license_type`
(equivalent `.license_type` key normalization by `DrmPolicy.FromKodiProperty`)
can retain only `DrmScheme`; `license_key`, key IDs, license URLs, other key
material are explicitly not retained. Only `license_type` `widevine`, `clearkey`,
`playready`, `fairplay`, `com.apple.fps` classification is verified; unknown
DRM declarations map `Unknown`; no verified DRM-enabled playback; verified
generated `Unknown` scheme-name discrepancy.

### Attributes

Verified attribute names include `tvg-id`, `tvg-name`, `tvg-logo`,
`group-title`, `type`, `tvg-type`, `catchup`, `catchup-source`, `catchup-days`,
`catchup-correction`, `catchup-correction-min`, `epg-channel-id`, `direct-source`.
Group / name / logo. `tvg-id`; `tvg-name`; `tvg-logo`; `IsRadio` heuristic:
group or name contains `radio`, or URL (query removed) ends with verified audio
extension `.mp3`, `.aac`, `.m4a`, `.ogg`, `.opus`, `.flac`, `.wma`, `.mp2`.
`Catchup` is true when `catchup` is non-null / nonblank and not `0`, `false`,
or `none`. `false` / `none` checks are case-insensitive; `0` is checked exactly;
other non-null values remain true. The value itself is stored `CatchupType`, and
`Catchup` bool is also set. `catchup-days` positive int;
`catchup-correction` / `catchup-correction-min` int; `CatchupSource`;
`DirectSource`; `DrmScheme`. No arbitrary header attributes (`http-user-agent`,
`http-referrer`, `EXTVLCOPT`) are read in shown parser.

### Playlist header EPG

`M3uHeader.UrlTvg`; `#EXTM3U url-tvg=...`, `x-tvg-url=...`; first non-empty
http(s) URLs split on commas; `ParseEpgUrls`; distinct case-insensitive;
relative URLs not registered. `RegisterEpgFeedsAsync`; manual `epgUrl` wins;
if source already has linked `EpgFeed`, no new / adoption; existing same URL
case-insensitive adopted if unlinked; existing linked same URL not re-added;
feed `SourceId`; app `EpgFeeds.LinkAsync`, `EpgFeeds.AddAsync`, `EpgFeeds`;
`EpgFeeds.RemoveBySourceAsync`.
On re-sync `RegisterEpgFeedsAsync` called for M3U local / remote if verified;
if source already has linked guide it leaves it alone; manual `epgUrl` isn't
passed on `ResyncSourceAsync`; header `url-tvg` can register only if no source
feed. `EnsureEpgFeedAsync`, `UpdateEpgFeedAsync`, `RemoveEpgFeedAsync`, `MoveEpgFeedAsync`.

## Live TV mapping

`CatalogChannelDraft`; `session.Add`. Native id `BuildNativeId`:

- hash = lowercase hex first 8 bytes of SHA256 UTF-8 `entry.Url`;
- if `tvg-id` nonblank, `nativeId = tvg-id + "#" + hash`; else `nativeId=hash`.
- Duplicate native id in same import returns false / increments `Skipped`;
  HD / SD variants sharing EPG id remain distinct because URL hashes differ;
  EPG key is `native_id` part before `#`, or whole native id if no `#`.
- `CategoryName=entry.GroupTitle` or empty; `CatalogImportSession` `Sem categoria`.
- `Name`, `LogoUrl`, `StreamUrl`, `IsRadio`, `SortKey`, `Catchup*`, `EpgChannelId`,
  `DirectSource`, `DrmScheme`; `ChannelNameCleanup.Clean`.
- `replaceExistingChannels=request.ReplaceExistingChannels`; `BeginImportAsync`;
  if true delete old `channels` + `categories` inside transaction then insert /
  upsert incoming; if false retain stale; single `CatalogImportSession.Commit`.
- `ImportAllAsync` `ReplaceExistingChannels`; `AppServices.ImportPlaylistAsync`
  initial default `PlaylistImportRequest.ReplaceExistingChannels=true`;
  re-sync passes `removeMissing`.

## VOD / series mapping

`M3uVodCollector.IsVodEntry`, `M3uEntry.IsVod`, `IsSeries`, `IsProgressiveVideo`,
`IsMovieGroup`, `IsSeriesGroup`, `MatchEpisode`, `Collect`.

### Classification verified

- `type` / `tvg-type` values checked include `series`, `vod`, `movie`, `live`.
  Actual `M3uEntry.IsVod` logic first checks `IsSeries`, `type` / `tvg-type`
  `vod` / `movie`; untagged progressive video or movie-group classification
  applies only when both `Type` and `TvgType` are null. An explicit `live`
  `type` or `tvg-type` therefore keeps an otherwise untagged progressive video
  Live because it blocks the untagged branch; no literal `Is(...,"live")` check
  exists. It doesn't override contradictory explicit `series`, `vod`, `movie`
  tags. Source comment “explicit `live` always wins” isn't a substitute for the
  shown conditions; verified Windows testing source doesn't add a test for every
  contradiction. Upstream Core `core-1.0.72` `M3uParser` has corresponding
  conditions + `M3uVodByExtensionTest` verification for explicit `tvg-type=live`.
- `IsSeries`: `type=series`, `tvg-type=series`, or series group title. Series
  groups include `serie`, `novela`, `telenovela`, folded accents / lowercase,
  plus `Season...`, `S01E...`, `1x05` episode matching for series name; group
  terms `filme`, `movie`, `cinema`, `vod`; private `Fold`.
- `IsVod`: series or `type=vod`, `type=movie`, `tvg-type=vod`, `tvg-type=movie`,
  or if no `type` + no `tvg-type`, progressive single video / movie group.
- `IsProgressiveVideo`: only last path segment video extension `.mp4`, `.m4v`,
  `.mkv`, `.avi`, `.mov`, `.wmv`, `.webm`, `.mpg`, `.mpeg`; query / fragment
  removed; HTTP(S), `file`, bare paths; manifest `.m3u8`, `.m3u`, `.ts` not
  classified by extension; no `.ts`. Video extensions list verified.
- `AudioExtensions` doesn't make VOD audio; radio remains Live TV.
- `CategoryName=GroupTitle` or `Movies` / `Series`; VOD `native_id` for movie
  `m:` + stable SHA256 first 10 bytes (20 lowercase hex chars) of `tvg-id` or
  URL; series `series:` + stable SHA256 first 10 bytes (20 lowercase hex chars)
  of `showName`; series name from episode regex or full entry name. Stable
  hash `StableHash`. `episodeId="e:" + StableHash(entry.Url)`.
- Series episodes patterns verified: `S01E05`, `S1E5`, separators; `Season N
  Episode N`, `Season N Ep N`, `Season N Ep. N`, punctuation; `1x05`;
  `SeasonNumber`, `EpisodeNumber`; unmatched entries season `1`, episode
  number increment per series in encountered order; `EpisodeOrder.Sort`.
- `SqliteVodWriter.UpsertSourceAsync`; `prune=request.PruneMissingVod`;
  `UpsertSourceAsync.PruneAsync`; no separate `UpsertTitleSectionAsync`.
- `M3uVodImporter` can process VOD-only streams; `ImportM3uVodAsync`; `ImportAllAsync`
  shared parse for full library.
- Live-only playlist returns early for VOD when `vodEntries.Count==0` and does
  not prune existing VOD; VOD-only playlist doesn't replace untouched live
  content? In `ImportAllAsync`, live session always opens and replace rules
  apply; VOD `UpsertSourceAsync` called only when VOD entries exist; if
  `replaceExistingChannels=true`, live channels would be replaced with incoming
  live set; no claim live-only VOD protection beyond VOD. State explicitly:
  empty live-only playlist does not prune previously-imported VOD.
- `PruneMissingVod`, `PruneMissing`, `removeMissing`, `replaceExisting` only
  requested; incoming kinds only pruned; M3U VOD `PruneAsync` has no separate
  catalog-shrink guard in verified code; Xtream has separate guard. No
  universal `removeMissing` behavior.

## EPG + catch-up

- XMLTV feed separate from M3U parser; XMLTV not parsed as M3U header content
  beyond `url-tvg` extraction. XMLTV `Programme` output keyed by lowercased
  channel id; `title`, `desc`, start/stop; `FeedDedupe`; `EpgPriority`.
- M3U `CatchupResolver.Resolve`, `CatchupUrl.ForM3u`. When `CatchupSource`
  is non-empty: `kind=append` uses `JoinQuery(liveUrl,FromTemplate(...))`;
  other kinds use `FromTemplate(...)`. Without `CatchupSource`:
  `kind=append` receives no generated source in verified `ForM3u`;
  `shift` / `timeshift` / `default` uses `utc` / `lutc`; `kind=xc` or `xtream`
  uses `XtreamStyle`. `kind.StartsWith("flussonic", Ordinal)` calls
  `Flussonic`, which returns output only for verified Flussonic URL shapes.
  `FromTemplate`, `Legacy`, `StartTokens`, `EndTokens`, `NowTokens`, `Duration`,
  `Offset`, `DateLetters`, format syntax. No exhaustive list of third-party
  `CatchupType` aliases is claimed.
- `CatchupCorrectionMin`, corrected start/end, `ServerTimeZone`, `CatchupPreferHls`.
  `CatchupUrl.ForM3u` shown receives no `preferHls`; `CatchupPreferHls` source
  is used by Xtream, not shown M3U `CatchupResolver`; **Windows M3U
  `CatchupPreferHls` persisted but not passed to `CatchupUrl.ForM3u`.**
- `PlayerView.UpdateCatchupAvailabilityAsync`, `PlayCatchupAsync`, `CatchupResolver`;
  `CatchupButton`, `Rewind`, `Forward`, `GoLive`; `Programme.CatchupUrl`;
  `GuideView.OnWatchCatchup` uses `Programme.CatchupUrl`, `GuideView.CatchupButton`
  checks `guide_catchup` + nonblank. `Programme.CatchupUrl` for M3U generated
  on demand by `CatchupResolver`, not precomputed at XMLTV fetch.

## Playback

`Channel.StreamUrl` direct provider URL; `DrmScheme`; `PlayerView.StartPlaybackCoreAsync`
→ `MpvPlayer`. `PlaybackRequest.UserAgent` / `Referer`, if resolver returns
them; verified plain M3U `StalkerPlaybackUrlResolver.ResolveAsync` returns
`ResolvedPlayback(stored,null,null)`, so per-source User-Agent / Referer are
not automatically passed to MPV for plain M3U in inspected path. `MpvPlayer`
defaults User-Agent `OwnTV/1.0`, Referer empty. Proxy app-wide. No codec /
container guarantee; in-app recognized non-`None` DRM scheme causes
`DrmPolicy.UnsupportedErrorCode`; no unprotected in-app fallback. Verified
`Unknown` naming discrepancy in Playback. External player
optional; receives URL argument only, not source UA / Referer in shown
`LaunchExternalPlayer`; verified external-player ordering discrepancy means
source inspection doesn't prove `MpvPlayer` DRM refusal runs first.

## Persistence

SQLite `sources`, `categories`, `channels`, `vod_titles`, `vod_episodes`,
`vod_metadata`, `vod_favorites`, `vod_history`, `vod_hidden`, `vod_progress`,
`vod_downloads`, `epg_feeds`, `epg_programmes`, `watch_history`, `sync_facts`;
`SqlitePlaylistPreferences`, `SqliteSourceFilterStore`. `settings` keys
`sources.categoryRegex`, `sources.showHiddenCategories`, not `sources` columns.
Source `Url`, `ImportOrigin`, `UserAgent`, `Referer`, `CatchupPreferHls`;
channel fields listed. `SqliteCategoryQuery`, `SqliteChannelQuery`,
`SqliteVodQuery`, `SqliteEpgFeedStore`, `SqliteProgrammeQuery`. No private
playlist contents are copied into this Wiki.

## Error handling + rollback

- `ArgumentNullException`, `ArgumentException`, `InvalidOperationException`;
  no origin / source name; no Content + FilePath; unsupported origin scheme;
  invalid optional `EpgUrl`; malformed XMLTV only reads valid `programme`
  rows; invalid playlist lines are skipped according parser, not abort unless
  stream read / cancellation / DB error. XMLTV invalid `programme` skipped.
- M3U invalid `#EXTINF` can become an entry with fallback name / blank fields;
  actual provider stream validity is checked at playback, not import.
- `CatalogImportSession.Dispose` rollback; `CatalogWriter.BeginImportAsync`
  deletions inside the live transaction; `CatalogImportSession.Commit`;
  `CatalogImportSession.Add` `_seenChannelIds`, `ON CONFLICT`, version checks.
  `M3uPlaylistImporter.ImportAsync` has one live transaction. No claim network
  stream itself is validated during import.
- `M3uPlaylistImporter.ImportAllAsync` uses a separate transaction sequence:
  it commits the live session first, then calls `SqliteVodWriter.UpsertSourceAsync`
  only when VOD entries exist. Failures before live commit roll back live;
  VOD `UpsertSourceAsync` is atomic for VOD; a VOD failure after live commit
  does not restore previously committed live changes; full source re-sync is not
  atomic across live + VOD + EPG. Failure during live + VOD import still runs
  `CleanupFailedSourceAsync`.
- `CleanupFailedSourceAsync` runs for created sources; it best-effort calls
  `CatalogWriter.DeleteSourceAsync`, removing committed live / VOD / EPG /
  source rows for that created source; best-effort cleanup failure doesn't
  replace original; existing source not removed; original error propagated.
  Existing source catalog may already have been partially changed when failure
  occurs after live commit; only the source row itself isn't removed. Provider
  registration `RegisterEpgFeedsAsync` in AppServices occurs after importer
  success and isn't part of importer rollback.
- HTTP non-success `EnsureSuccessStatusCode` / `HttpRequestException`; local
  file read errors; `OperationCanceledException`; `CancellationToken` at parser
  line reads, provider reads, DB writes. Cancellation before live commit rolls
  back live; cancellation inside VOD rolls back VOD; earlier committed phases
  aren't claimed restored unless created-source cleanup runs.
- App logs + localized status; `AppLogger`; `ServiceErrors`. No secrets.

## Re-sync

`AppServices.ResyncSourceAsync sourceKind=m3u`; local / remote; `Source.ImportOrigin
?? Source.Url`; `NameCleanup`; `Source.UserAgent`, `Source.Referer`,
`Source.CatchupPreferHls`; `ReplaceExistingChannels=removeMissing`;
`PruneMissingVod=removeMissing`; `SourceResyncResult`. `M3uPlaylistImporter`
re-import preserves provider config verified; existing source not removed on
failed re-import; `RegisterEpgFeedsAsync`. `RefreshDuePlaylistsAsync`
`PlaylistRefreshMode`, auto refresh at startup; no verified recurring timer.

## Tests

- `tests/OwnTV.Core.Tests/M3uPlaylistParserTests.cs`: attributes / URLs, BOM /
  CRLF / `EXTGRP`, orphan / unknown directives, `tvg-name`, URL tail, empty,
  `url-tvg`, `x-tvg-url`, header no guide.
- `tests/OwnTV.Infrastructure.Storage.Tests/M3uVodTests`: type / group
  classification, tagged / untagged episodes, live + movie, shared source;
  `Repair_MergesLegacyVodSourceIntoM3u`.
- `tests/OwnTV.Infrastructure.Storage.Tests/M3uPhase3Tests`: EPG header,
  duplicate names, re-import, failure source creation / preservation.
- `tests/OwnTV.Infrastructure.Storage.Tests/{CatalogStorageTests,CatalogWriterDeleteSourceTests,PlaylistEditAndPruneTests,SourceResyncTests,SourceScopeTests,VodWriterResyncTests,EpgSourceTests,EpgFeedSourceLinkTests,CleanNamesImportTests}.cs`.
- Full suite result in [Build and Testing](Build-and-Testing.md).

## Upstream comparison

| Behavior | Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|---|
| Source / local + remote | `M3uSyncer`, `LocalPlaylistFile`, `M3uParser`, `SourceEditor`. | `SourceKind.M3U`, `AddSourceForm`, local `.m3u` / `.m3u8` Mobile README, remote. | Local + HTTP(S) + `file://`; Xtream `get.php` detection. | Partially verified | Not every upstream local URI scheme (`content://`, Android storage) applies; `content://` not accepted by Windows `LocalPlaylistPath`. | Real playlist tests. |
| Classification | `M3uParser`, `M3uVod*`, `M3uReclassifiedLive`, stable keys, `MediaType`. | Core. | `M3uVodCollector`, type/group/progressive rules. | Partially verified | **Explicit `live`**: source comment `always wins`; actual Windows + Core conditions show it blocks untagged progressive, not contradictory VOD / series; Core `M3uVodByExtensionTest`. Native key scheme differs. | Construct provider samples incl contradictions. |
| Stream headers / DRM | `StreamHeaders`, `DrmConfig`, Kodi properties, manifest type. | Core. | Only `DrmScheme` retained; no key material; headers not shown. | Partially verified | Windows no DRM; no per-channel UA / Referer from M3U shown; `CatchupPreferHls` not passed to `CatchupUrl.ForM3u`. | Verify provider headers separately. |
| Sync / prune | `SyncSupport`, stable upserts, `Prune*`, `M3uReclassifiedLive`, scheduler. | Core. | `SqliteVodWriter`, `CatalogWriter`, `Prune*`; startup refresh. | Partially verified | Shrink protection provider-specific; scheduling differs. | Catalog-shrink matrix. |
| EPG | `url-tvg`, `x-tvg-url`, XMLTV, `EpgPriority`, auto match. | EPG sources + Core. | `url-tvg` / `x-tvg-url`, `EpgFeed`, `XmltvEpgSource`. | Partially verified | No auto-match verified; reduced XMLTV; feed registration rules. | Real XMLTV provider test. |
| Catch-up | `CatchupUrl`, `M3U catch-up`, `CatchupType`, `CatchupSource`, `CatchupCorrection`. | Core. | `CatchupUrl.ForM3u`, tags, `CatchupResolver`. | Partially verified | `CatchupPreferHls` not passed to M3U `CatchupUrl.ForM3u`; provider variants unknown. | Real catch-up samples. |

## Known limitations

- No rendered real M3U playlist, remote provider, protected stream, series
  variant matrix, or real XMLTV provider tested. Committed tests are source /
  automated verification only; full suite passed in this task, not live-provider.
- Unknown `CatchupType` / `CatchupSource` values return no catch-up unless
  verified `CatchupUrl.ForM3u` branch applies; provider-specific forms may
  require implementation.
- **Explicit `live` classification difference must be verified before porting**;
  source comments from upstream Core are not silently substituted for Windows
  behavior.
- No per-channel HTTP header retention in shown Windows M3U parser; no
  Referer / User-Agent per-source injection verified for plain M3U playback.
- No automatic EPG matching verified in Windows.
- No arbitrary XMLTV catch-up URL parsing in shown XMLTV reader.
- No `content://` origin; no Android local-file scheme; no `.m3u8` content
  sniffing when `LocalPlaylistPath` points to a local `.m3u8`; local any file
  picker doesn't restrict extension but `File.Exists` controls local import.
- No separate cache TTL for M3U source content; source re-sync / playlist
  refresh required.
- No verified DRM-enabled playback; scheme-only `DrmScheme`; key material not
  retained. Verified generated `Unknown` scheme-name + external-player ordering
  discrepancies.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for parser / importer / caller / test inspection; Partially verified for live
  provider behavior.
- [`src/OwnTV.Infrastructure.Catalog/M3uPlaylistParser.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/M3uPlaylistParser.cs) — `M3uEntry`, `M3uHeader`, `M3uPlaylistParser`, `ParseAsync`, `ParseExtInf`, `ParseHeader`, `FindNameSeparator`, `LooksLikeRadio`;
  `PendingEntry.FallbackName`.
- [`src/OwnTV.Infrastructure.Catalog/M3uPlaylistImporter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/M3uPlaylistImporter.cs) — `ImportAsync`, `ImportAllAsync`, `BuildNativeId`, `ParseEpgUrls`, `CleanupFailedSourceAsync`, `ReplaceExistingChannels`, `PruneMissingVod`.
- [`src/OwnTV.Infrastructure.Catalog/M3uVodCollector.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/M3uVodCollector.cs); `M3uVodImporter`; `M3uSources`.
- `src/OwnTV.Infrastructure.Storage/{CatalogWriter,CatalogImportSession,SqliteVodWriter,SqliteChannelQuery,SqliteVodQuery,SqliteEpgFeedStore,SqliteProgrammeQuery,SqliteEpgStore}.cs`.
- `src/OwnTV.Core/F2/{EpgFeeds,CatchupResolver}.cs`; `src/OwnTV.Core/Ports/IPlaylistImporter.cs`;
  `src/OwnTV.Core/Playback/DrmPolicy.cs`; `src/OwnTV.Core/Domain/ChannelNameCleanup.cs`.
- `src/OwnTV.Desktop.App/AppServices.cs`; `Views/SettingsView.xaml.cs`; `Views/PlayerView.xaml.cs`; `Views/GuideView.xaml.cs`; `Views/MainWindow.xaml.cs`; `StalkerPlaybackUrlResolver.cs`;
  `M3u*` callers `AppServices.ImportPlaylistAsync`, `AppServices.ImportM3uVodAsync`, `AppServices.ResyncSourceAsync`, `RegisterEpgFeedsAsync`, `EnsureEpgFeedAsync`.
- `src/OwnTV.Desktop.App/Views/PlayerView.xaml.cs` `LaunchExternalPlayer`, `StartPlaybackCoreAsync`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, tag `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/java/tv/own/owntv/core/parser/M3uParser.kt`, `core/src/test/java/tv/own/owntv/core/parser/M3u*`, `core/src/main/java/tv/own/owntv/core/sync/M3uSyncer.kt`, `M3uVod*`, `M3uReclassifiedLive`, `LocalPlaylistFile`, `epg`, `repository/SourceEditor`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main/java/tv/own/owntv/mobile/ui/setup/AddSourceForm.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/screens/settings/AddSourcePage.kt`, `README.md`, `extras/USER_GUIDE.md`.

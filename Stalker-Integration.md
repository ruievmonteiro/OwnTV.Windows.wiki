# Stalker Integration

## Purpose

Document verified Stalker / Ministra portal integration: source creation,
portal normalization, MAC / device authentication, handshake, HTTP protocol,
Live TV, VOD / series, EPG, catch-up state, stream resolution, persistence,
re-sync, cancellation, errors, tests, upstream comparison, and limitations at
OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

Source kind `stalker`, `StalkerSources.Kind="stalker"`. `StalkerEpgOptions`
carries `PortalUrl`, `Token`, `ChannelMap`, `StreamTemplate`, `Mac`,
`SerialNumber`, `DeviceId`, `DeviceId2`, `Signature`, `UserAgent`, `Referer`,
`Login`, `Password`. `IsConfigured` currently checks only nonblank `PortalUrl`;
caller `AppServices.ImportStalkerLibraryAsync` requires configured portal; UI
requires MAC + valid portal. No claim all provider-required auth fields are
checked by `StalkerPortalClient.EnsureConfigured`, which checks `IsConfigured`.

`StalkerPortalSource`, `StalkerPortalClient`, `StalkerUris`, `StalkerChannelParser`,
`StalkerCatalogImporter`, `StalkerVodSource`, `StalkerVodParser`,
`StalkerVodImporter`, `StalkerEpgSource`, `StalkerEpgParser`, `StalkerArt`,
`StalkerPlaybackUrlResolver`, `VodPlaybackUrlResolver`, `AppServices`.

## Source creation / settings

### `SettingsView.AddPlaylistAsync kind="stalker"`

- Portal URL + MAC required in UI; optional login / password; optional Serial
  Number; Device ID; Device ID2; Signature; device model preset User-Agent;
  User-Agent; Referer; `PlaylistRefresh`; `SyncScopeChoice.Now`, `Later`, `Off`
  per Live / Movies / Series.
- `CanonicalizeMac`; invalid MAC rejected; `IsValidPortalUrl`; `origin` trim;
  `portalBox`, `macBox`, `usernameBox`, `passwordBox`, `serialNumberBox`,
  `deviceIdBox`, `deviceId2Box`, `signatureBox`, `userAgentBox`, `refererBox`.
- `SaveEpgSettingsAsync(settings with { PortalUrl=origin, Mac=canonicalMac,
  Token=null, Login=..., Password=..., SerialNumber=..., DeviceId=...,
  DeviceId2=..., Signature=..., UserAgent=..., Referer=... })`.
- `AppServices.ImportStalkerLibraryAsync(sourceName,progress,ct,live,movies,series)`.
- `AppServices.SaveEpgSettingsAsync`, `AppServices.UpdateSourceDetailsAsync`,
  `UpdatePlaylistSourceAsync`, per-source `mac`, `UserAgent`, `Referer`,
  `Username`, `Password`, sync scope; `AppServices.GetStalkerMac`.
- `AppServices.DeleteSourceAsync`, `CatalogWriter.DeleteSourceAsync`,
  `EpgFeeds.RemoveBySourceAsync`, `PlaylistPreferencesStore.RemoveSourceAsync`,
  `SourceConnectionTestStore.RemoveSourceAsync`.

### Portal URL normalization

`StalkerUris.BuildApiBase` trims, removes trailing `/`, strips verified suffix
`/c`, `/server`, `/stalker_portal` case-insensitively. `BuildReferer` =
`{api-base}/c/index.html`. `BuildHandshakeUri`, `BuildChannelsUri`,
`BuildGenresUri`, `BuildEpgUri`, `BuildBulkEpgUri`, `BuildStreamUri`,
`BuildProfileUri`, `BuildAccountInfoUri`, `BuildVodCategoriesUri`,
`BuildVodListUri`, `BuildVodInfoUri`, `BuildVodStreamUri`, `BuildLoadUri`.
`BuildLoadUri` target `{api-base}/server/load.php`, query `type`, `action`,
`JsHttpRequest=1-xml`, additional nonblank parameters URL-escaped. Portal URL
may contain origin + optional sub-path. `AppServices.PortalKey` normalized
trim / trailing `/` / lowercase for per-portal MAC. `SqliteEpgSettings.StalkerMacKey`
also normalized key `stalker.mac.` + trimmed / trailing `/` + lowercase portal.

## Source matching / persistence

`CatalogWriter.EnsureSourceAsync`, `EnsureSourceWithStatusAsync`;
`CatalogSourceDescriptor(sourceName,stalker,portalUrl,portalUrl,
PreserveProviderConfig=true,SyncLive...,SyncMovies...,SyncSeries...)`.
Source `Url`, `ImportOrigin`, portal URL, `Name`, provider `Username`,
`Password`, `UserAgent`, `Referer`; `kind`, `url`, `username`; source `id`.
`PreserveProviderConfig` prevents verified accidental provider overwrite on
re-import. `StalkerSources.RepairAsync`, `StalkerSources.MergeLegacyAsync`,
`LegacySourceMerge` repair legacy `stalker-vod`, `stalker-series`, or legacy
Stalker source shapes according verified source; don't assume all historical
versions. `AppServices.ImportStalkerVodAsync`, `ImportM3uVodAsync` separate;
`MoviesView` can invoke `ImportStalkerVodAsync` in verified caller. Source
scope `sync_live`, `sync_movies`, `sync_series`; per-section add `SyncScopeChoice`;
`SyncRemainder` pattern in Stalker uses `SyncStalkerSourceScopeAsync`, not
Xtream `SyncRemainderAsync`.

## `SyncScopeChoice`

- `Now`: section enabled + fetched immediately.
- `Later`: section enabled + not fetched immediately; `AppServices` starts
  background `SyncStalkerSourceScopeAsync`, which can run live `StalkerCatalogImporter`
  + `StalkerVodScope`; `pruneMissing=false`; background cancellation token
  passed by caller in verified method; `AppServices` startup `ResyncSourceAsync`
  uses `CancellationToken`; add-source path uses caller `token`, not `CancellationToken.None`
  for Stalker Later in verified `SettingsView`; `Xtream` uses `CancellationToken.None`.
  No shared assumption; verify caller.
- `Off`: section not fetched + `sync_*=false`; existing cache not claimed removed;
  at least one section required in UI; `AppServices.ImportStalkerLibraryAsync`
  returns empty result if all `Off`.
- Source re-sync `ResyncSourceAsync removeMissing`; `ReplaceExisting`;
  `PruneMissing`; `SourceResyncResult`; `ScopeTurnedOn` in shared
  `UpdateSourceDetailsAsync` can mark resync needed.

## HTTP protocol

`StalkerPortalClient` uses `HttpClient`, GET `HttpRequestMessage`. Constructed
without external client in app, owns client + disposes it; `HttpClient.Timeout`
`30s`. `StalkerVodSource` owns `45s` when no external client. Source test uses
`15s`. `GetStringAsync`, `GetBodyAsync`, `EnsureTokenAsync`, `GetStringAsync`
retry **once** after invalidating token when `IsAuthFailure(body)`.
`IsAuthFailure` true for blank body, body containing `Access Denied`, body
containing `not authorized` (case-insensitive); it does not rely only on HTTP
status. `response.EnsureSuccessStatusCode`; `InvalidOperationException` on
explicit portal refusal / missing token / `create_link` failure / JSON `js`
shape where verified; `JsonException` possible; `OperationCanceledException`
propagated. No retry for cancellation. HTTP non-success not converted to empty
catalogue in `StalkerPortalClient`; higher Stalker VOD reads have explicit
per-category / per-page / per-kind fallbacks and warnings. Cancellation isn't
mistaken for provider failure.

### Headers / identity

- `Cookie`: `mac={mac}` when nonblank; `stb_lang=en`; `timezone=Europe/London`;
  `token={token}` when present. `Authorization: Bearer {token}` when token.
- `User-Agent`: source-specific if nonblank else verified MAG250-style
  `Mozilla/5.0 (QtEmbedded; U; Linux; C) AppleWebKit/533.3 (KHTML, like
  Gecko) MAG250 stbapp ver: 2 rev: 250 Safari/533.3`.
- `X-User-Agent`: `Model: {MagModel(userAgent)}; Link: WiFi`; `MagModel`
  recognizes verified MAG model substrings, fallback `MAG200`.
- `Referer`: explicit if nonblank else `BuildReferer(portalUrl)`.
- MAC `CanonicalizeMac` in UI; `mac` trim in client; no claim server accepts
  every MAC format. `_stalkerMacs` per portal; `EpgSettings.Mac`;
  `SaveStalkerMacAsync`. Source add stores per-portal MAC + per-source fields.
- `SerialNumber`, `DeviceId`, `DeviceId2`, `Signature`; `auth_second_step`;
  `sn`, `device_id`, `device_id2`, `signature`; `hd=1`. `Signature` persisted
  but its exact provider-side semantics are provider-dependent / **Unknown**
  beyond verified query construction.
- Optional `do_auth`: if `Login` nonblank, `BuildDoAuthUri(apiBase,login,
  password,deviceId,deviceId2,...)`; query `login`, `password`, `device_id`,
  `device_id2`; `JsHttpRequest=1-xml`; `IsDoAuthAccepted`. **URL query contains
  credentials**, but no actual value is printed. `Password` null → empty;
  `Login` trim. `IsDoAuthAccepted` treats explicit JSON `js=false` as rejected;
  plain text accepted unless auth-failure markers; other invalid JSON accepted
  with verified comment because some portals answer plain text.
- `BuildProfileUri`; `get_profile`; `auth_second_step`; portal `XMLTV` adoption
  is **not shown in inspected Windows `StalkerPortalClient`, `StalkerEpgSource`,
  `AppServices`; upstream Core `StalkerSyncer.adoptPortalXmltvUrl` was verified
  in tag `core-1.0.72`, but Windows registration remains Unknown.**

### Handshake

`EnsureTokenAsync`:

1. If `_options.Token` nonblank, return it and skip handshake.
2. If cached `_token` unexpired, return it; `_tokenExpires`.
3. Serialize `_gate`.
4. Re-check cache; `BuildHandshakeUri`; `GetBodyAsync(...,token=null)`.
5. Check `IsAuthFailure`; reject blank / denied.
6. Parse JSON `js.token`; reject blank.
7. `apiBase` from `BuildHandshakeUri` `GetLeftPart(UriPartial.Path)`.
8. Optional `do_auth`, `get_profile`.
9. `_token=token`; `_tokenExpires=UtcNow + TokenLifetime`.
`TokenLifetime=30min`. Invalidate + retry once after body-level auth failure;
`InvalidateToken`. No token refresh on every request; no claim portal token is
persisted long-term; `EpgSettings.Token` can supply token + skip handshake,
and per-portal persisted value is **MAC**, not automatically `_token`.

## Live TV

`StalkerPortalSource.ListChannelsAsync`, `LoadGenresAsync`, `BuildChannelsUri`,
`BuildGenresUri`, `StalkerChannelParser.Parse`, `ParseGenres`. `get_all_channels`
not per-genre paging in Windows live import. Genre request `get_genres`; failed
or rejected `get_genres` falls back to inline category fields when not
cancellation; output categories `genre id→title`, `xmltv_id`, `cat_id`,
`genres_str`, `tv_genre_id`; `FirstGenre`; `FirstCategoryId`. Channel id
`id` / `ch_id`; name `name`; command `cmd`; logo `logo`; XMLTV key `xmltv_id`
or `id`; `ChannelMap` `tvg-id=stalkerChannelId` reverse / forward map; logo
`StalkerCatalogImporter.ResolveLogoUrl`, absolute / relative `/` / portal
relative handling. `StalkerChannel.Id`, `EpgKey`, `Name`, `CategoryName`,
`LogoUrl`, `IsRadio=false`, `Cmd`.

`StalkerCatalogImporter`:

- `_source.ListChannelsAsync`.
- `EnsureSourceAsync`; `BeginImportAsync(request.ReplaceExisting)`.
- `CatalogChannelDraft(BuildNativeId(channel), name,category,stream,logo,isRadio,sort)`.
- `BuildNativeId`: `epg-key#{lowercase hex first 8 bytes SHA256(portal-url\nchannel-id)}`;
  EPG key uses `EpgKey`, fallback `Id`. Native id stable across channel `cmd`
  token changes. `StreamUrl="stalker:" + id + "\n" + cmd`. Category; `SortKey`
  zero-padded portal order. `Skipped` duplicate `NativeId`. `Session.Commit`.
- `SourceKind`; `CatalogChanged`; `QueueTrendingRefresh`.
- Source `EpgKey`, `native_id` mapping `ListStalkerChannelIdsAsync`; `channelId→key`.
- If session fails, `CatalogImportSession.Dispose` rolls back channels /
  categories; `EnsureSourceAsync` has already run; **no `CatalogWriter.DeleteSourceAsync`
  cleanup for created source is shown in `StalkerCatalogImporter`.** No claim
  source removal on every failed Stalker live import.

`StalkerPlaybackUrlResolver`:

- Stored `stalker:{channelId}` or `stalker:{channelId}\n{cmd}`; `Prefix=stalker:`;
  `channelId`, `cmd`. Stored `stalkervod:` is not handled here; VOD uses
  `VodPlaybackUrlResolver`.
- `channel.Id.SourceId`; `ISourceRepository.GetAsync`; source kind `stalker`;
  source `Url`; fallback `EpgSettings.PortalUrl`; `GetPortal`; `_portals`
  cache per URL; `PortalKey`. `_macForPortal` per-portal MAC; global `Mac`;
  `Token`, `ChannelMap`, `StreamTemplate` passed; **shown `GetPortal` does not
  pass per-source Login / Password / SerialNumber / DeviceId / DeviceId2 /
  Signature / Referer / source UserAgent into `StalkerPortalSource`; app
  `OptionsForEpgSourceAsync` includes per-source overrides for catalog / EPG,
  not proof playback uses them.**
- `ResolveStreamUrlAsync(channelId,cmd,ct)`; `StalkerPortalSource.ResolveStreamUrlAsync`.
- Output `ResolvedPlayback(url,"OwnTV/1.0",referer=BuildReferer(portal))`;
  `MpvPlayer`.
- `create_link` `BuildStreamUri(portal,cmd)` type `itv`; `js.cmd`; `js.error`;
  accepts `ok` error; finds `ffmpeg ` in `js.cmd` and returns text after
  first occurrence, trimmed; `cmd` can contain newline-
  separated alternatives in VOD; live `cmd` single. Empty command rejected.
- `PlayerView` `_needsFresh` on reconnect; `ReconnectAsync`; `_refresh`;
  comment says portal URLs carry single-use token + `create_link` runs every
  play. `PlayerView` `_playback` refresh for reconnect, not cached `js.cmd`.
- `GuideView.WatchGroup`, `ChannelRequested`, `MainWindow.OpenChannelAsync`,
  `LiveView`, Sports caller shared resolver.

## VOD / series

`StalkerVodSource`, `StalkerVodImporter`, `StalkerVodParser`. Source `VodKind.Movie`
+ `VodKind.Series`; one `VodTitle` source; `SeriesKey`; `NativeId`; `s:` series
keys produced by parser; `m:` movie keys; `series:` vs `s:` distinction not
confused. `VodKey(sourceId,nativeId)`. Categories. `VodTitle.StreamUrl` stores a `stalkervod:`-prefixed command reference, not
a final single-use URL; `CmdCandidates` / `FallbackCmd`, `cmd`, `file`, `link`
provide commands; `VodEpisode.StreamUrl` stores episode command references.
`VodPlaybackUrlResolver` strips `stalkervod:` and calls
`IStalkerVodSource.ResolveStreamUrlAsync`. `VodPlaybackUrlResolver.Prefix="stalkervod:"`.
`PlaybackResolver` source not passed to VOD resolver for per-source details in
shown construction; `VodPlaybackUrlResolver` created from global `StalkerVod`
+ `PortalUrl`.

### `ListAllAsync`

- Reads VOD + series categories `get_categories` type `vod` / `series`.
- `category_id`; `category_name`; fallback category `*`, `All`.
- `get_ordered_list`; `sortby=added`; `p={page}`; `category`; `p=1`;
  `MaxPageConcurrency=8`; `DefaultMaxPagesPerCategory=1000`;
  `_maxPagesPerCategory`; `TotalItems`, `MaxPageItems`, `MaxPageItems`
  fallback `TotalItems.Count`; page calculation; `seen` dedupe `VodKey.Value`.
- Shows filed among films `is_series` in upstream; Windows `StalkerVodParser`
  `Splits shows found among films` comment; **runtime verification Unknown
  unless provider emits it; don't infer all portals.**
- Live lists / VOD lists stored as-is; episodes not fetched per title.
- Source failed category reads + page failures produce `warnings`, per-kind
  category failure doesn't lose other kind; empty + warnings doesn't prune
  existing in `StalkerVodImporter`; empty + no warnings gets
  `The portal returned no movie or series titles.`
- `VodCatalogBatch` `Titles`, `Episodes=[]`, `Warnings`; `VodImportResult`.
- `UpsertSourceAsync`, `PruneMissing`, `includeMovies`, `includeSeries`;
  `prune` only `PruneMissing && includeMovies && includeSeries`;
  source `SyncMovies`, `SyncSeries` filtering happens at query / source scope,
  verified `SyncScopeChoice`; `MoviesView`, `Series`.
- `EpisodeOrder.Sort`, `VodEpisodeMerge`; output titles sorted kind /
  category / name; episodes returned inside `VodEpisode` conversion when
  provider `get_series_info` supplies them in `ListEpisodesAsync`, but
  `ListAllAsync` returns no episodes.

### Lazy episodes

`VodLibraryService.ListEpisodesAsync`. Stalker `s:` series id
`seriesKey.NativeId[2..]`, `ListEpisodesAsync(nativeId,ct)`.
Cached `vod_episodes`; `_writer.UpsertEpisodesAsync`; `_query.ListEpisodesAsync`.
`StalkerVodSource.ListEpisodesAsync`, `BuildVodInfoUri(portal,series=true,id)`
type `series` `get_series_info`, fallback type `vod` `get_vod_info`; **shows
filed among films use type=vod for info on some portals**. `StalkerVodParser.ParseInfo`;
`SeasonNumber`, `EpisodeNumber`, `Name`, `StreamUrl`, `StillUrl`, `Plot`,
`DurationSecs`, `AirDate`, `NativeId`, `SeriesKey`; `EpisodeOrder`. Failed
series-info attempts return empty / cached according `VodLibraryService` +
`StalkerVodSource`, not invent episodes.

### VOD `create_link`

`ResolveStreamUrlAsync(cmd)`:

- Split `cmd` on newline into candidates; remove blank; trim.
- For each candidate, try `BuildVodStreamUri(portal,series=false,cmd)` then
  `series=true`, type `vod` / `series`, action `create_link`; `cmd`.
- `StalkerVodParser.ResolveStream`, returns first nonblank resolved URL.
- Any non-cancellation error for a candidate / series type recorded, try next;
  cancellation propagated. If none, `InvalidOperationException`.
- Live VOD `VodPlaybackUrlResolver` output User-Agent `OwnTV/1.0`, Referer
  `BuildReferer(portalUrl)`. No DRM key / scheme shown in `StalkerVod`; no
  DRM-enabled path.

## EPG

`StalkerEpgSource`, `StalkerEpgParser`, `AppServices.RefreshEpgAsync` Stalker
branch, `OptionsForEpgSourceAsync`, `SqliteEpgSettings`. `EpgRequest.ChannelKeys`,
`FromUtc`, `ToUtc`, `ChannelIdMap`. `EpgBatch`, `Programme`, `EpgFetchProgress`.
Per-source keys from `ListEpgKeysAsync(sourceId)`; `ListStalkerChannelIdsAsync`.
`Source.EpgEnabled`, `EpgRefreshHours`, `EpgUseLogos`, `EpgStatus`,
`EpgChannels`, `EpgProgrammes`, `EpgLastSyncUtc`. Standalone `EpgFeeds` separate.
Category filters can produce `StalkerEpgMappingException`; app logs filtered
programmes discarded + `REGEX`; `Sources.SaveEpgConfigAsync` disabled on
mapping exception + `EpgStatus.DisabledNoChannels` verified app catch; no
claim condition is triggered by every empty guide.

### `StalkerEpgSource.FetchAsync`

1. `TryFetchBulkAsync`, `BuildBulkEpgUri(portal,hours,token=null)` type `itv`
   action `get_epg_info`, `period=hours`; hours clamp `1..720`, `ceil`, null
   if no `ToUtc`; `StalkerEpgParser.Parse`.
2. `hours` from `(ToUtc-FromUtc).TotalHours`; `FromUtc`, `ToUtc`.
3. `Filter`; `reverseMap`, `forwardMap`, `ChannelIds`, `ChannelIdMap`;
   canonical key; `ChannelKey`; `StartUtc`, `EndUtc`; `wanted`; filter
   `EndUtc <= FromUtc`, `StartUtc >= ToUtc`; dedupe `(canonical,StartUtc.Ticks)`.
4. If bulk non-empty + mapped count >0 return; if recognised keys but no
   currently requested programmes return empty; otherwise `StalkerEpgMappingException`.
5. If bulk empty, per-channel `BuildEpgUri`, `channel_id`, `period`, `period`
   numeric hours `1..720`, null no horizon. `MaxConcurrency=8`.
   `Parallel.ForEachAsync`; `channelId` `forwardMap` / `ChannelIds` / key;
   per-channel failed channels tolerated + `firstFailure`; progress per
   completed; cancellation. If jobs non-empty + all bodies null throw
   `InvalidOperationException`. Partial per-channel success returns partial
   filtered output, not throw. `StalkerEpgParser.Parse`, `Filter`.
- `TryFetchBulkAsync` failures (non-cancellation) return null per-channel;
  cancellation propagated; older portals rejecting bulk fall back per-channel.
- `PeriodsFor` legacy period helper exists, not shown used by `FetchCoreAsync`
  numeric period in inspected code; verified tests `PeriodsFor_*`.
- `StalkerEpgParser` accepts verified Stalker XML-like / JSON programme
  variants; `ParseStamp`, `Programme`, `Catchup*`. **No invented `CatchupUrl`
  output for Stalker unless `StalkerEpgParser` sets it from verified provider
  fields.**
- `SqliteEpgStore.ApplyAsync`, `epg_programmes`, `catchup_url`, `fetched_at_ms`;
  `SqliteProgrammeQuery`, `EpgPriority`, `GuideView`, `PlayerView`.
- `ApplyEpgLogosAsync`, `Sources.UpdateEpgLogosAsync`, `EpgUseLogos`, portal
  `ListChannelsAsync`, `ResolveLogoUrl`, `EpgKey`, logo `native_id` prefix
  matching. Failure logged + doesn't fail EPG sync.
- `OptionsForEpgSourceAsync`, per-portal MAC `_stalkerMacs`, `EpgSettings`;
  per-source Username / Password / UserAgent / Referer / Url override global
  where nonblank in app; `Source.CatchupDays` not shown feeding
  `Channel.Catchup`, separate.

### Catch-up status for Stalker

`Channel.Catchup`, `Channel.CatchupDays`, `Channel.CatchupSource`,
`Channel.CatchupType`, `Channel.CatchupCorrectionMin`, `Programme.CatchupUrl`,
`Source.CatchupDays`. Inspected `StalkerCatalogImporter` doesn't set
`Channel.Catchup*`. `Programme.CatchupUrl`, however, is populated by `StalkerEpgParser`. XMLTV
checks `catchup`, `catchup-url`, `url`, `properties.url`; JSON checks `catchup`,
`catchup_url`, `url`. `GuideView` can play `Programme.CatchupUrl`.
`CatchupResolver` can process `Channel.CatchupSource` + `Channel.CatchupType`
if `Channel.Catchup` is set, but no Stalker `Channel.Catchup*` population is
claimed. `PlayerView.UpdateCatchupAvailabilityAsync` enables controls if
`source.CatchupDays>0`, but `PlayCatchupAsync` returns unless `CatchupResolver.Resolve` returns URL. No Stalker Xtream timeshift fallback is invented.

## Error handling + cancellation

- UI + AppServices `ArgumentException`, `InvalidOperationException`, `ArgumentNullException`.
- `Error.StalkerImportPortal`, `Error.OriginUnavailable`
  localized messages used in app paths; exact translated text not reproduced.
- Stalker `InvalidOperationException`, `JsonException`, `HttpRequestException`,
  `SocketException`, `OperationCanceledException`, `StalkerEpgMappingException`.
- Live `HttpClient` HTTP failures; auth body failure retry once. Verified
  runtime strings include Portuguese `O portal Stalker recusou as credenciais
  (MAC).`, `O portal Stalker recusou o MAC.`, `O portal Stalker não devolveu um
  token.`, `O canal Stalker não tem um comando de stream.`, `O portal não
  devolveu um stream.`, `O portal não devolveu um stream de vídeo.`, `O portal
  Stalker não devolveu dados de programação.`; login rejection runtime string
  is English `Portal login rejected - check the username and password.`;
  `StalkerEpgMappingException` has a Portuguese mapping-filter message. No
  secrets shown.
- `LoadGenresAsync`, per-kind / per-page warnings; `StalkerVodImporter` empty
  keeps existing; source fields preserved; no invented transaction cleanup.
- `CancellationToken`; `_gate`; `_client`; `_ownedClient`; `Dispose`; `_portals`;
  app `CancellationTokenSource`; startup / background token details provider
  specific; `OperationCanceledException` never converted to provider warning
  when caller cancellation requested.
- Global `AppLogger`, `SetStatus`, `ShowError`, `ServiceErrors`. Logs are not
  read or reproduced; no private URLs / MAC / password / token values.

## Re-sync + auto-refresh

`ResyncSourceAsync` Stalker; `OptionsForEpgSourceAsync`; `IsConfigured`;
`source.Name`, `removeMissing`, `NameCleanup`, `Mac`, `PortalUrl`, source
provider config; `StalkerCatalogImporter` + `StalkerVodImporter`;
`prune=removeMissing`; `ReplaceExisting=removeMissing`. `ResyncSourceAsync`
applies `PruneMissing`. `RefreshDuePlaylistsAsync`, `PlaylistPreferences`,
`Source.UpdatedAtUtc`, startup-only. `RefreshDueEpgSourcesAsync`, `EpgRefresh`
clamp `1..720`, `EpgRefreshHours`. `EpgSettings.RefreshHours` + per-source
`EpgRefreshHours`, `SqliteEpgSettings.MinRefreshHours`, `MaxRefreshHours`,
`DefaultRefreshHours`. `AppServices.SaveEpgSettingsAsync`. `M3u` / `Xtream` /
Stalker source repair at startup. No real portal tested.

## Tests

Verified committed tests `tests/OwnTV.Infrastructure.Stalker.Tests`:

- `StalkerPortalSourceTests`: `Parser_ReadsPortalChannelList`,
  `ListChannelsAsync_UsesPortalGenresAsCategories`,
  `ListChannelsAsync_FallsBackToGenresStringWhenGenresAreUnavailable`,
  `Parser_ResolvesCategoriesFromGenreMap`, `BuildStreamUri_UsesLoadPhpAndEscapesCmd`,
  `ListChannelsAsync_MapsEpgKeysAndSendsMacAndToken`,
  `ResolveStreamUrlAsync_UsesCreateLinkAndStripsFfmpeg`,
  `Requests_PerformHandshakeWhenTokenIsMissing`.
- `StalkerEpgTests`: stamp variants, catch-up variants, JSON programmes,
  URI escaping + token, `PeriodsFor`, map/filter/dedupe, progress + failed
  channels, all-failed, bulk, portal IDs, mapping stop, empty.
- `StalkerVodTests`: `BuildVodListUri_UsesPagedOrderedListLikeCore`,
  `ParsePage_ReadsPagingTotalsAndSplitsShowsFoundAmongFilms`,
  `ParsePage_KeepsCmdFromListingLikeCore`.
- `tests/OwnTV.Infrastructure.Storage.Tests/StalkerCatalogImporterTests`:
  EPG key + stable stream, portal order, relative logos, clear; source
  unification; `StalkerCatalogImporterTests`; `StalkerSourceUnificationTests`;
  `SourceResyncTests` `StalkerImporter_ReportsEmptyCatalogueInsteadOfSilentSuccess`.
- `VodLibraryLazyEpisodesTests`, `VodWriterResyncTests`, `VodMetadataBatchTests`,
  `EpgPersistenceTests`, `EpgSourceTests`, `SourceScopeTests`, `SourceResyncTests`.
- Full suite result in [Build and Testing](Build-and-Testing.md); no live
  Ministra / Stalker portal tested.

## Upstream comparison

| Behavior | Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|---|
| Source adding | `StalkerClient`, `StalkerAuthManager`, `StalkerCredentials`, `SourceEditor`; MAC + serial + device IDs + signature + login/password; per-section scope. | `AddSourceForm`, `AddSourcePage`, `SourceKind.STALKER`, `SyncScopeChoice`. | `SettingsView` + `StalkerEpgOptions` + `SqliteEpgSettings`; `CatalogWriter`. | Partially verified | Field labels / defaults / source matching may differ; `Catchup*` etc. | Field-by-field Mobile parity. |
| Live sync | `StalkerSyncer.syncLive`, `get_all_channels`, `get_genres`, per-genre fallback, stable keys, `Cmd`, EPG; `StalkerCatalog*`. | Core-backed. | `StalkerCatalogImporter`, `get_all_channels`, `get_genres`, stable `stalker:`, shared catalog. | Partially verified | No verified per-genre live fallback in Windows; no `Catchup*` population shown; created-source failure cleanup differs. | Real portal + truncated list test. |
| VOD / series | `StalkerSyncer.syncMovies`, `syncSeries`, `syncPagedCatalog`, `get_ordered_list`, per-category pages, concurrency, `is_series`, `syncSeriesFromFilms`, `syncSeriesInFilms`, lazy episodes. | Core-backed. | `StalkerVodSource` pages VOD + series, `MaxPageConcurrency=8`, `MaxPage`, `get_ordered_list`, lazy episodes. | Partially verified | `showsInFilmCatalogue`, series-in-films split not verified as Windows automatic; adaptive portal ceiling not verified; partial page + prune semantics differ. | Real portal + partial-page + series-split tests. |
| EPG | `StalkerEpgLoader`, `StalkerSyncer.adoptPortalXmltvUrl`, `EpgSyncScheduler`, `Catchup`, `EpgMatcher`, `EpgAutoMatcher`. | Mobile Guide + EPG sources. | `StalkerEpgSource`, bulk + per-channel + `MaxConcurrency=8`, `ChannelMap`, `EpgPriority`; XMLTV separate. | Partially verified | No auto match verified; no XMLTV adoption verified in Windows; scheduling differs; `CatchupUrl` only if provider/parser supplies. | Auto-match + XMLTV + catch-up provider test. |
| Playback | `StreamUrlResolver`, `create_link`, MAG details; `DrmPolicy`; dual playback. | `PlayerScreen`, `PlayerSources`, Core. | `StalkerPlaybackUrlResolver`, `VodPlaybackUrlResolver`, `create_link`, `MpvPlayer`. | Partially verified | No DRM; per-source fields not all passed to playback; no ExoPlayer; single-use refresh. | Real single-use token test. |
| Scheduling | `CatalogSyncScheduler`, `AutoRefresh`, `EpgSyncScheduler`, adaptive portal ceiling, background `CatalogBackfill`. | `WorkManager`, Mobile scheduling. | Startup-only provider refresh + EPG + `SyncCoordinator`. | Partially verified | Windows no verified adaptive portal ceiling / foreground recheck / persistent WorkManager; `SyncScopeChoice.Later`. | Runtime scheduling test. |

## Known limitations

- No real Stalker / Ministra portal; provider-specific optional endpoints,
  paging totals, `is_series`, XMLTV, archive / catch-up fields, login flows,
  signatures, stream commands, and error responses remain provider-dependent /
  **Unknown** until tested.
- No auto matching, DRM, ExoPlayer, adaptive portal ceiling, XMLTV adoption,
  or per-source full playback credentials verified in Windows inspected paths.
- **Catch-up controls can be enabled without `CatchupResolver` returning a URL**
  in verified `PlayerView.UpdateCatchupAvailabilityAsync`; no control visibility
  alone proves provider support.
- `GiveUpMs`, `CatchupDays`, `CatchupPreferHls`, `CatchupType`, `CatchupSource`
  are shared fields; no claim Stalker populates them.
- `SourceConnectionTester.TestStalkerAsync`, not `Xtream`, uses `account_info`
  + verified fields; source test doesn't prove streams work.
- Full scheduling / backfill / cache invalidation parity not verified.
- No credentials, token, MAC, private URLs, real portal data, or logs reproduced.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for inspected source / tests; Partially verified for provider runtime.
- `src/OwnTV.Core/Ports/Epg.cs`; `VodPorts.cs`; `Domain.cs`; `SyncScopeChoice.cs`.
- `src/OwnTV.Core/F2/CatchupResolver.cs`; `EpgFeeds.cs`.
- `src/OwnTV.Infrastructure.Stalker/{StalkerPortalClient,StalkerPortalSource,StalkerUris,StalkerEpgOptions,StalkerChannelParser,StalkerVodSource,StalkerVodParser,StalkerEpgSource,StalkerEpgParser,StalkerArt}.cs`.
- `src/OwnTV.Infrastructure.Catalog/{StalkerCatalogImporter,StalkerVodImporter,StalkerSources,M3uSources}.cs`.
- `src/OwnTV.Infrastructure.Storage/{CatalogWriter,CatalogImportSession,SqliteSourceRepository,SqliteChannelQuery,SqliteVodQuery,SqliteVodWriter,SqliteEpgStore,SqliteProgrammeQuery,SqliteEpgSettings,SqliteEpgFeedStore}.cs`.
- `src/OwnTV.Desktop.App/{AppServices,StalkerPlaybackUrlResolver,VodPlaybackUrlResolver,SourceConnectionTester}.cs`; `Views/{SettingsView,MainWindow,MoviesView,GuideView,PlayerView,LiveView}.*`.
- `src/OwnTV.Application/{Vod,Ports}`; `src/OwnTV.Player.Mpv/MpvPlayer.cs`; `src/OwnTV.Core/Playback/DrmPolicy.cs`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/java/tv/own/owntv/core/stalker/{StalkerClient,StalkerAuthManager,StalkerCredentials,StalkerEpgLoader,StreamUrlResolver}.kt`, `core/src/main/java/tv/own/owntv/core/sync/StalkerSyncer.kt`, `M3u*`, `epg`, `repository/SourceEditor`, tests.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main/java/tv/own/owntv/mobile/ui/setup/AddSourceForm.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/screens/settings/AddSourcePage.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/player/PlayerScreen.kt`, `PlayerSourcesSheet.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/screens/guide/GuideViewModel.kt`, `README.md`.

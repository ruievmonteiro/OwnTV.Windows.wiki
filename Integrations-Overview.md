# Integrations Overview

## Purpose

Map verified source integrations, shared contracts, authentication, transport,
catalog/VOD/EPG/catch-up/playback outputs, configuration, persistence, errors,
cancellation, tests, upstream comparisons, and limitations at OwnTV.Windows
commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

OwnTV.Windows implements three verified provider kinds. All produce shared
`Source`, `Category`, `Channel`, `VodTitle`, `VodEpisode`, `Programme`, and
`ResolvedPlayback` data or relevant subsets. Provider-specific parsing remains
in infrastructure; Core contains contracts and pure URL / EPG / catch-up rules;
WPF never constructs infrastructure according `AppServices` composition
comment. Final playback engine is single libmpv (`MpvPlayer`); DRM-declared
streams are refused.

```mermaid
flowchart TD
    Xtream[Xtream panel] --> XC[XtreamClient + XtreamCatalogImporter]
    M3U[M3U/M3U8 local or HTTP(S)] --> MC[M3uPlaylistParser + M3uPlaylistImporter]
    Stalker[Stalker / Ministra portal] --> SC[StalkerPortalClient + Stalker*Importer]
    XC --> Shared[CatalogWriter + SqliteVodWriter + SqliteEpgStore]
    MC --> Shared
    SC --> Shared
    Shared --> DB[(SQLite)]
    DB --> Views[Live / Guide / Movies / Series]
    XC --> Playback[Provider URLs + catch-up]
    MC --> Playback
    SC --> StalkerResolve[StalkerPlaybackUrlResolver + VodPlaybackUrlResolver]
    Playback --> Mpv[MpvPlayer]
    StalkerResolve --> Mpv
    M3UVod[M3U VOD + series] --> Shared
    M3UVod --> Playback
```

## Integration matrix

| Integration | Origin / auth | Catalog | VOD / series | EPG | Catch-up | Playback resolution | Windows source | Verification |
|---|---|---|---|---|---|---|---|---|
| [Xtream Integration](Xtream-Integration.md) | Server URL, username, password; optional User-Agent / Referer; `PreferHls`; proxy / DNS; no OAuth verified. | Live categories/channels; live `tv_archive`, `tv_archive_duration`; Xtream URL rules; source scope. | Movie / series lists; series episodes lazy; provider artwork; `get_series_info`; Xtream VOD extensions. | `get_short_epg`; `get_simple_data_table`; server timezone; `EpgChannelId`; source EPG. | `XtreamUrl.Timeshift`; `CatchupUrl.ForXtream`; `timeshift.php` alternate; `CatchupPreferHls`; `CatchupDays`; `CatchupCorrectionMin` only M3U not Xtream; Xtream `CatchupType=xtream`. | `XtreamUrl.Live`, `Movie`, `Episode`, `Timeshift`; `PreferHls`; direct `ResolvedPlayback`. | `XtreamClient`, `XtreamCatalogImporter`, `XtreamCatalogParser`, `XtreamUrl`, `AppServices`, `PlayerView`. | Partially verified; no live panel. |
| [M3U Integration](M3U-Integration.md) | Local `.m3u` / `.m3u8`, `file://`, HTTP(S); optional User-Agent / Referer; optional provider Xtream `get.php` detection in Settings; no provider login in plain M3U. | `EXTINF`, groups, logo, `tvg-id`, `tvg-name`, radio; duplicate stable keys; `ChannelNameCleanup`. | `M3uVodCollector`; movie/series classification; per-episode grouping; optional XMLTV separate. | `url-tvg` / `x-tvg-url`; `RegisterEpgFeedsAsync`; `EpgFeeds`; optional `EpgUrl`; XMLTV. | `CatchupResolver`; `CatchupUrl.ForM3u`; `append`, `shift`, `timeshift`, `default`, `flussonic*`, `xc`, `xtream`, custom `CatchupSource`; `CatchupDays`, `CatchupCorrectionMin`, `CatchupType`, `CatchupPreferHls`. | Direct stream URL or generated catch-up; no `stalker:`. | `M3uPlaylistParser`, `M3uPlaylistImporter`, `M3uVodImporter`, `M3uSources`, `AppServices.ImportPlaylistAsync`. | Partially verified; tests + source, no real playlist provider. |
| [Stalker Integration](Stalker-Integration.md) | Portal URL normalization; MAC; optional serial / device IDs / signature; optional login/password; token; per-portal MAC; source/provider options; User-Agent / Referer; proxy / DNS. | `get_all_channels`; `get_genres`; `get_ordered_list`; `get_categories`; `get_profile`; portal command `cmd`; categories; logos. | `StalkerVodSource`; `StalkerVodImporter`; `StalkerVodParser`; VOD / series; lazy episodes; `get_series_info` / `get_vod_info`; `get_ordered_list`. | `get_epg_info`; bulk + per-channel; `ChannelMap`; XMLTV IDs; upstream `get_profile` XMLTV adoption verified, Windows use **Unknown**; `EpgFeeds`. | `CatchupResolver` checks `Channel.Catchup` first; shown `StalkerCatalogImporter` does not populate `Catchup*`; `CatchupUrl.ForM3u` can handle `CatchupType` + `CatchupSource` if those channel fields are set, but no Stalker population is claimed. `PlayerView.UpdateCatchupAvailabilityAsync` can enable controls from source state without `CatchupResolver` returning a URL. `Programme.CatchupUrl` can be supplied independently by `StalkerEpgParser`; `GuideView` checks it. | `stalker:` + `create_link`; `StalkerPlaybackUrlResolver`; `stalkervod:` + `create_link`; `VodPlaybackUrlResolver`. | `StalkerPortalClient`, `StalkerPortalSource`, `StalkerCatalogImporter`, `StalkerVod*`, `StalkerEpg*`. | Partially verified; no live Ministra. |

## Shared source configuration

`Source` fields verified in [Domain Model](Domain-Model.md). Source adding /
editing in `SettingsView.AddPlaylistAsync`, `SettingsView.AddPlaylistAsync`
callers, `AppServices.Import*`, `AppServices.UpdateSourceDetailsAsync`,
`AppServices.UpdatePlaylistSourceAsync`, `AppServices.SaveProviderConfigAsync`
indirectly, `SqliteSourceRepository.SaveProviderConfigAsync`. Per-source:

- Xtream `Source` fields: `Username`, `Password`, `UserAgent`, `Referer`,
  `PreferHls`, `CatchupDays`, `CatchupPreferHls`, `ServerTimeZone`, `GiveUpMs`,
  `SyncLive`, `SyncMovies`, `SyncSeries`. Xtream `Channel` fields include
  `Catchup`, `CatchupDays`, `CatchupSource`, `CatchupType`, `EpgChannelId`,
  `DirectSource`, `DrmScheme`; verified Xtream imports set `CatchupType=xtream`
  and `CatchupSource=null`, `CatchupCorrectionMin=0`. `CatchupSource` /
  `CatchupType` are not `Source` fields.
- M3U `Source` fields: `Url`, `ImportOrigin`, `UserAgent`, `Referer`,
  `CatchupPreferHls`, `SyncLive`, `SyncMovies`, `SyncSeries`. M3U `Channel`
  fields come from entries: `Catchup`, `CatchupDays`, `CatchupSource`,
  `CatchupType`, `CatchupCorrectionMin`, `EpgChannelId`, `DirectSource`,
  `DrmScheme`; `CatchupPreferHls` is source-level persistence not shown passed
  to `CatchupUrl.ForM3u`.
- Stalker: `Url`, `ImportOrigin`, `Username`, `Password`, `UserAgent`,
  `Referer`, `SyncLive`, `SyncMovies`, `SyncSeries`, `EpgSettings.Mac`,
  `SerialNumber`, `DeviceId`, `DeviceId2`, `Signature`, `Token`, `ChannelMap`,
  `StreamTemplate`, `Login`, `Password`, per-portal `stalker.mac.*`.
- EPG standalone `EpgFeed`, `SqliteEpgFeedStore`, source `Epg*`, source links.
- `PlaylistPreferences`, auto refresh, default source, name cleanup, source
  filters, profile filtering; `SourceConnectionTest`.

## Shared persistence

`CatalogWriter`, `CatalogImportSession`, `SqliteVodWriter`, `SqliteEpgStore`,
`SqliteSourceRepository`, `SqliteVodQuery`, `SqliteChannelQuery`,
`SqliteProgrammeQuery`, `SqliteEpgFeedStore`, `SqlitePlaylistPreferences`,
`SqliteSourceFilterStore`. `Source.Kind`; `CatalogSourceDescriptor`; `ChannelId`;
`VodKey`; `ChannelKey`; `epg_source_id`. No provider-specific separate channel
tables are created. No DRM key material is persisted.

## Shared HTTP

`NetworkClientFactory`, `HttpClient`, `SocketsHttpHandler`, `ProxyConfig`,
`DnsConfig`, `DnsWire`, `BoundedDns`, `NetworkRedaction`. GET operations in
provider clients; `ResponseHeadersRead`; success checks; cancellation;
User-Agent; Referer only where implemented; source URLs; no private URLs.
Provider-specific `XtreamUrl`, `StalkerUris`, M3U request construction. Stream
playback uses libmpv `http-proxy`, User-Agent, Referer; `PlaybackRequest.HttpProxy`
from `AppServices.MpvProxy`. Proxy `ToMpvProxy` uses HTTP proxy; no SOCKS.
See [HTTP Client](HTTP-Client.md), [Authentication](Authentication.md).

## Source creation, sync, removal

`SettingsView` offers Xtream, M3U, Stalker kinds. `AppServices.ImportXtreamSourceAsync`,
`ImportXtreamAsync`, `ImportPlaylistAsync`, `ImportStalkerLibraryAsync`,
`SaveEpgSettingsAsync`, `ImportStalkerChannelsAsync`, `ImportStalkerVodAsync`,
`ImportM3uVodAsync`. `SyncScopeChoice.Now`, `Later`, `Off`.
`AppServices.ResyncSourceAsync`, `SourceResyncResult`, `PlaylistImportResult`,
`VodImportResult`, `removeMissing`. `M3uSources.RepairAsync`,
`StalkerSources.RepairAsync`, `LegacySourceMerge`, `StalkerSources.MergeLegacyAsync`
repair / merge verified source identities at startup / import.
`AppServices.DeleteSourceAsync`, `CatalogWriter.DeleteSourceAsync`,
`CatalogWriter.ClearAsync`, `EpgFeeds.RemoveBySourceAsync`,
`PlaylistPreferencesStore.RemoveSourceAsync`, `SourceConnectionTestStore.RemoveSourceAsync`.

## EPG + catch-up outputs

`Programme`, `EpgBatch`, `EpgRequest`, `EpgFetchProgress`, `GuideWindow`,
`EpgFeed`, `EpgPriority`, `Programme.CatchupUrl`, `CatchupResolver`, `CatchupUrl`,
`XtreamUrl`, `CatchupJumps`, `ArchiveGuidePlan`. `SqliteEpgStore` retention;
`SqliteProgrammeQuery`. `GuideView`, `PlayerView`. `PlaybackRequest` fields
`Url`, `UserAgent`, `Referer`, `StartPositionSeconds`, `Title`, `IsLive`,
`HttpProxy`, `Speed`, `DrmScheme`. No catch-up requires DRM.

## Error handling and cancellation

- Required arguments (`SourceName`, server, username, password, portal, MAC,
  origin, stream command) throw `ArgumentException` / `ArgumentNullException` /
  `InvalidOperationException` at verified boundaries. Invalid source kind /
  origin / EPG URL rejected.
- Provider HTTP non-success → `HttpRequestException`, `response.EnsureSuccessStatusCode`,
  Xtream non-success custom `HttpRequestException`, Stalker `InvalidOperationException`,
  JSON `JsonException`, XML `XmlException` where applicable. No claim all provider
  errors are normalized to one type.
- Provider-specific partial / rollback / warning / empty behavior in linked pages.
- `CancellationToken`; `OperationCanceledException`; source-level cancellation;
  UI `CancellationTokenSource`; background tasks use `CancellationToken.None`
  in verified Stalker / Xtream remainder paths, so caller cancellation cannot
  be assumed after handing background work.
- Logging `AppLogger`, localized `ServiceErrors`, `SetStatus`, `MessageBox`,
  `ShowError`, `Progress`, `UiProgress`. No secrets recorded in Wiki.

## Upstream comparison

| Feature | Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|---|
| Source kinds | Xtream, M3U (including local), Stalker; `SourceEditor`. | `SourceKind.XTREAM`, `M3U`, `STALKER`; `AddSourceForm`, `AddSourcePage`. | Same three verified kinds. | Partially verified | Windows doesn't expose every Core / Mobile add path (remote fill, backup import, existing profiles). | Confirm extra source-add paths only if requested. |
| Shared engine | Core canonical contracts + playback; `SyncManager`. | Mobile shell + Core. | C# reimplementation + mpv. | Partially verified | No full Core feature set; no ExoPlayer. | See Feature Parity Matrix. |
| EPG + catch-up | Xtream / Stalker / XMLTV; `EpgSyncer`, `CatchupUrl`, `EpgPriority`; `core-1.0.72`. | Mobile EPG screens + Core. | Xtream / Stalker + XMLTV; `EpgFeeds`; catch-up. | Partially verified | No auto-match verified in Windows; scheduling differences; XMLTV reduced. | Specific provider test. |

## Known limitations

- No real Xtream, M3U remote, Stalker portal, XMLTV, or stream test.
- Stalker compatibility across all Ministra versions is not claimed; verified
  fallbacks apply only to implemented endpoints / shapes; other failures are
  reported.
- Xtream `SourceConnectionTester.TestAsync` returns `Unsupported`; Xtream
  checking exists in `Xtream.IsXtreamAccountAsync` for provider M3U-link
  detection, not a generic Xtream source test.
- `GiveUpMs` persisted but no verified runtime consumer; `Referer`, `UserAgent`,
  `CatchupPreferHls`, `PreferHls`, `ServerTimeZone`, `CatchupDays` are applied
  only on verified paths, not universally.
- `DrmScheme` causes explicit refusal, not DRM-enabled playback.
- Full upstream parity not verified; **Unknown** cells in Feature Parity Matrix
  must not be read as unimplemented or implemented.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for shared contracts and named paths; Partially verified for provider runtime.
- `src/OwnTV.Core/Domain/Domain.cs`, `Vod.cs`, `SyncScopeChoice.cs`;
  `src/OwnTV.Core/Ports/{IPlaylistImporter,Repositories,Queries,Epg,VodPorts,ChannelFavorites}.cs`;
  `src/OwnTV.Core/F2/{Xtream,EpgFeeds,CatchupResolver,Ports,NetworkConfig}.cs`;
  `src/OwnTV.Core/Playback/DrmPolicy.cs`.
- `src/OwnTV.Infrastructure.Catalog/XtreamClient.cs`; `XtreamCatalogImporter.cs`;
  `src/OwnTV.Core/F2/Xtream.cs` (`XtreamCatalogParser`); `M3uPlaylistParser.cs`;
  `M3uPlaylistImporter.cs`; `M3uVodCollector.cs`; `M3uVodImporter.cs`;
  `StalkerCatalogImporter.cs`; `XmltvEpgSource.cs`.
- `src/OwnTV.Infrastructure.Stalker/StalkerPortalClient.cs`;
  `StalkerPortalSource.cs`; `StalkerVodSource.cs`; `StalkerVodParser.cs`;
  `StalkerEpgSource.cs`; `StalkerEpgParser.cs`.
- `src/OwnTV.Infrastructure.Storage/*`; `src/OwnTV.Desktop.App/{AppServices,StalkerPlaybackUrlResolver,VodPlaybackUrlResolver,SourceConnectionTester}.cs`;
  `src/OwnTV.Desktop.App/Views/{SettingsView,MainWindow,PlayerView,GuideView,MoviesView,LiveView}.*`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/java/tv/own/owntv/core/sync`, `epg`, `stalker`, `parser`, `repository`, `core/src/test`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main/java/tv/own/owntv/mobile/ui/setup/AddSourceForm.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/screens/settings/AddSourcePage.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/player/PlayerScreen.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/screens/guide/GuideViewModel.kt`, `README.md`, `gradle/libs.versions.toml`.

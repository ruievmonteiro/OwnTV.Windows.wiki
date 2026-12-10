# HTTP Client

## Purpose

Document verified `HttpClient` construction, proxy / DNS, request headers,
success checks, streaming, timeouts, cancellation, provider-specific requests,
errors, callers, tests, upstream comparison, and limitations at OwnTV.Windows
commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

`NetworkClientFactory.Create(ProxyConfig,DnsConfig)` returns `HttpClient` with
`SocketsHttpHandler`. `AppServices.RebuildNetworkClients` constructs separate
`_playlistClient`, `_f2Client`, `_introClient`, `_sportsClient`, applies same
snapshot `Proxy`, `Dns`, disposes previous clients. Xtream `XtreamClient`,
XMLTV `XmltvEpgSource`, `SourceConnectionTester`, provider metadata / EPG /
logos use appropriate verified clients. Stalker `StalkerPortalClient` can own
a `HttpClient` or receive one. `ChannelLogoCache` has separate static
`HttpClient`. No global shared client singleton in `NetworkClientFactory` is
shown.

## Handler configuration

```csharp
var handler = new SocketsHttpHandler
{
    AutomaticDecompression = DecompressionMethods.All,
    PooledConnectionLifetime = TimeSpan.FromMinutes(5),
};
```

- `AutomaticDecompression`; `PooledConnectionLifetime`; `NoDelay` for custom
  DNS sockets; `MaxConnectionsPerServer` only in separate `ChannelLogoCache`
  client. No response caching handler is configured in `NetworkClientFactory`.
- Proxy `ProxyConfig.Usable` = enabled + nonblank host + port `1..65535`.
  `ProxyConfig.ToUri` uses `http://`; optional URL-escaped `username:password@`;
  `HasAuth`. `WebProxy`, `UseProxy`. No SOCKS. App-wide only. `ToMpvProxy`
  passes HTTP proxy to libmpv. No per-source proxy.
- Custom DNS only when proxy not usable + `DnsConfig.Enabled`. `ConnectCallback`
  `BoundedDns`; `ConfiguredDnsResolver`; `Socket`; `NetworkStream`. Caller's
  `DnsEndPoint.Host`, `DnsEndPoint.Port`. TLS / SNI remains HTTP stack;
  socket destination rewritten to returned IP. IP literals bypass custom
  resolver query in `ConfiguredDnsResolver`. Platform DNS fallback.
- `DnsConfig` `Host`, `Port`, `DohUrl`, `PlainUsable`, `DohUsable`, `DohPresets`.
  `ConfiguredDnsResolver.ResolveAsync`, `QueryUdpAsync`, `QueryDohAsync`.
  `DnsWire.Query`, `DnsWire.Answers`; A (`1`) + AAAA (`28`). UDP port `53`
  default; trim; no extra DNS credentials. `QueryDohAsync` HTTP POST
  `application/dns-message`, `Accept application/dns-message`, no auth shown;
  URL validation `http` / `https`.
- `BoundedDns` `_timeout=5s`, `_staleTimeout=1s`, `_lastGood`, `_inFlight`,
  `WaitAsync`, `TimeoutException`, caller `OperationCanceledException`; return
  stale last-good if present; last-good answer; `HostNotFound`; in-memory
  `ConcurrentDictionary`, case-insensitive. `ConfiguredDnsResolver` catches
  non-cancellation custom DNS failure + empty answers and falls back platform;
  caller cancellation rethrown. `QueryUdpAsync.ReceiveAsync().WaitAsync(5s,ct)`.
- `NetworkRedaction.Redact`, `QuerySecret`, `UrlCredentials`, secret query keys
  incl `password`, `pass`, `token`, `secret`, `key`, `***`; output safety
  helper not proof all logs scrubbed. No secrets printed here.

## Requests + responses

### Shared provider requests

- `HttpMethod.Get`, `HttpRequestMessage`, `Uri`, `UriKind.Absolute`, URL-escaped
  query / path values per provider; `Uri.EscapeDataString`. `XtreamUrl`, `StalkerUris`.
- `HttpCompletionOption.ResponseHeadersRead` for catalog / EPG / logos / playback
  probes; body read async; response disposed; content stream disposed.
- Success check `IsSuccessStatusCode`, `EnsureSuccessStatusCode`, custom
  Xtream non-success `HttpRequestException`, `Xtream request failed with {code}`,
  `busy` for `458` / `509`. No retry-on-status in `NetworkClientFactory`;
  provider retry only verified in called components. `XtreamClient.IsXtreamAccountAsync`
  returns false on non-cancellation error; cancellation rethrown. Stalker has
  body-level `IsAuthFailure` retry once; no HTTP status retry in shown
  `StalkerPortalClient`. `MpvStartLadder` doesn't apply to provider HTTP.
- `User-Agent`, `Referer`, source UA/referer conditionally added; `Xtream` UA;
  M3U UA; XMLTV UA; Stalker headers; `EpgFeed.UserAgent`. `HttpRequestMessage.Headers.TryAddWithoutValidation`
  where used, `Headers.UserAgent.ParseAdd`, `Headers.Accept`, `Headers.ContentType`;
  `Range` in Xtream `ProbeHlsAsync`. No `Content-Type` on GET unless verified.
- JSON `System.Text.Json`, `JsonDocument`, `DeserializeAsyncEnumerable`, `JsonSerializerOptions`
  `AllowTrailingCommas`, `ReadCommentHandling=Skip`, case sensitivity per
  parser. `PropertyNameCaseInsensitive=false` in `XtreamCatalogParser`.
- XML `XmlReader`, `XmlReaderSettings.Async`, `DtdProcessing.Ignore`,
  `XmlResolver=null`, `IgnoreComments`, `IgnoreWhitespace`; no external XML
  entities; streaming not full DOM. M3U streaming not full playlist in memory.
- `CancellationToken`; `ReadLineAsync(ct)`, `ReadAsStreamAsync(ct)`,
  `ReadAsByteArrayAsync`, `ReadAsStringAsync(ct)`, `JsonDocument.ParseAsync(...,cancellationToken)`,
  `HttpClient.SendAsync(...,ct)`, `WaitAsync(...,ct)`. `XmlReader.ReadAsync`
  cancellation boundaries in inspected code are not claimed per XML node.
- `OperationCanceledException`, `TimeoutException`, `HttpRequestException`,
  `SocketException`, `IOException`, `JsonException`, `XmlException`,
  `InvalidOperationException`; timeout vs caller cancellation only asserted
  where code distinguishes `ct.IsCancellationRequested`. `HttpClient.Timeout`
  values must be checked per component; `NetworkClientFactory` sets none.

### Component timeouts

| Component | Timeout / lifetime verified | Notes |
|---|---|---|
| `NetworkClientFactory` | `PooledConnectionLifetime=5m`; no `HttpClient.Timeout` set. | Applies to app-created clients. No global request timeout invented. |
| `StalkerPortalClient` | Owned `HttpClient.Timeout=30s`; `_tokenExpires=+30min`. | External injected `httpClient` may have its own timeout. |
| `StalkerVodSource` | Owned `HttpClient.Timeout=45s`. | `MaxPageConcurrency=8`, `DefaultMaxPagesPerCategory=1000`. |
| `SourceConnectionTester.TestStalkerAsync` | `HttpClient.Timeout=15s`. | Account info source test. |
| `ChannelLogoCache` | `HttpClient.Timeout=6s`; max bytes `2_000_000`; `FailureTtl=1h`. | Separate `SocketsHandler`. |
| `XtreamClient`, M3U, XMLTV, metadata | No explicit timeout shown in component; `HttpClient` passed in. | Caller token / handler configuration determines. |
| `BoundedDns` | `_timeout=5s`, `_staleTimeout=1s`, `5s` UDP receive. | `_timeout` and `_staleTimeout` are `TimeSpan.FromMilliseconds(5000)` and `TimeSpan.FromMilliseconds(1000)`. No global `HttpClient.Timeout` is inferred. |

### Callers

- M3U `AppServices.GetPlaylistResponseAsync`, `AppServices.ImportPlaylistAsync`,
  `AppServices.ResyncSourceAsync`; `M3uPlaylistImporter`.
- Xtream `XtreamClient`; `XtreamCatalogImporter`; `AppServices.ImportXtream*`;
  `AppServices.RefreshXtreamEpgAsync`; `VodLibraryService`; source `ProbeXtreamHlsAsync`.
- Stalker `StalkerPortalClient`; `StalkerPortalSource`, `StalkerVodSource`,
  `StalkerEpgSource`; `AppServices`, `StalkerPlaybackUrlResolver`, `VodPlaybackUrlResolver`.
- EPG `XmltvEpgSource`, `SqliteEpgFeedStore`, `AppServices.RefreshEpgFeedAsync`;
  `SqliteEpgStore`.
- Logos `ChannelLogoCache`, `StalkerCatalogImporter.ResolveLogoUrl`,
  `StalkerArt.ResolveUrl`, `VodArtwork`, `HeroImageLoader`.
- Metadata `TmdbVodClient`, `TheIntroDbClient`, `EspnSportsSource`, `TrendingService`,
  `VodLibraryService`, `HomeLibraryService`.
- Updates `GitHubReleaseSource`, `UpdateDownloader`; disabled by `UpdateDistribution`.
- Local sync `HttpPairingClient`, `HttpAutoSyncTransport`, `LocalSyncServer`,
  `SyncEndpointHandler`, `SyncCoordinator`; local HTTP clients / listener
  separate from provider `HttpClient`.

### `TheIntroDB`, TMDB, ESPN, updates

Details only to verified degree inspected; no API key / secret value recorded.
`TheIntroDbClient`, `TmdbVodClient`, `EspnSportsSource`, `GitHubReleaseSource`,
`UpdateDownloader`, `THIRD_PARTY_NOTICES`. See [Known Limitations](Known-Limitations.md).

## Error handling

- Network failure logs at caller; operation-level fallback / warning / rollback
  provider-specific. No blanket conversion to empty catalogue.
- HTTP non-success `EnsureSuccessStatusCode`, provider custom; no retry unless
  called component implements. `LoadGenresAsync` returns empty only
  non-cancellation failure. `StalkerVodSource` per-page failure warnings +
  empty preservation. Xtream import rollback on exception.
- `AppLogger`, `ServiceErrors`, `UiProgress`, `SetStatus`, `ShowError`. No
  credentials / private URLs in this Wiki. No claim `NetworkRedaction` wraps
  all `AppLogger` output; only verified uses inspected.
- Dispatcher / task exception handlers log + surface; unobserved tasks marked
  observed in `App.OnUnobservedTaskException` after log.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `HttpClient` `tv.own.owntv.core.network.HttpClient`, `StreamHeaders`, proxy / DNS `Core 1.0.72`; retries + adaptive portal limiter in providers. | Core + Android networking; no shell-specific implementation. | `SocketsHttpHandler`, custom DNS, `BoundedDns`, shared `HttpClient`. | Partially verified | No global retry; no adaptive portal ceiling verified; timeouts component-specific; headers applied per verified component. | Compare provider retry policy / traffic shaping if needed. |
| Xtream / Stalker / M3U request URLs + paging. | Mobile calls Core. | Actual inspected Windows requests listed. | Verified for named calls | Windows doesn't implement all upstream requests; see provider pages. | Real traffic capture only with sanitized safe environment. |

## Known limitations

- No real network capture, proxy auth test, DNS-over-HTTPS test, custom UDP DNS
  test, provider test, rate-limit test, retry test, timeout test, or rendered
  request inspection was run; only source + automated tests.
- No global `HttpClient.Timeout`, retry policy, cache, per-source proxy,
  per-source stream header injection, SOCKS, DRM, or content-type invented.
- `GiveUpMs` persisted but no verified runtime consumer.
- No global `HttpClient.Timeout` is invented; component timeouts above are
  from inspected component configuration.
- No private URLs, headers, credentials, response bodies, logs, or captured
  payloads included.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named configuration / calls; Partially verified for real network runtime.
- [`src/OwnTV.Infrastructure.Network/NetworkClientFactory.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Network/NetworkClientFactory.cs)
- [`src/OwnTV.Infrastructure.Network/DnsWire.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Network/DnsWire.cs); `MpvNetworkOptions`.
- [`src/OwnTV.Core/F2/NetworkConfig.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/F2/NetworkConfig.cs) — `ProxyConfig`, `DnsConfig`, `DohPresets`, `BoundedDns`, `NetworkRedaction`.
- `XtreamClient`, `M3uPlaylistImporter`, `XmltvEpgSource`, `StalkerPortalClient`,
  `StalkerVodSource`, `StalkerEpgSource`, `TmdbVodClient`, `TheIntroDbClient`,
  `EspnSportsSource`, `GitHubReleaseSource`, `UpdateDownloader`, `ChannelLogos`.
- `AppServices`, `SourceConnectionTester`, `HttpPairingClient`, `HttpAutoSyncTransport`, `LocalSyncServer`.
- Relevant tests `XtreamClientTests`, `M3uPhase3Tests`, `StalkerPortalSourceTests`,
  `StalkerVodTests`, `StalkerEpgTests`, `EpgSourceTests`, `Xmltv` tests where
  present, `SourceConnectionTestStoreTests`, `Network*` tests if present,
  `HmacRequestSignerTests`, `LocalSyncIntegrationTests`. No test name is
  claimed unless committed source was inspected.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/java/tv/own/owntv/core/network`, `HttpClient`, `StreamHeaders`, `AdaptivePortalLimiter`, provider clients.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `settings.gradle.kts`, Core-powered networking.

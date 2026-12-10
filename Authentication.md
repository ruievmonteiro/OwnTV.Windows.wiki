# Authentication

## Purpose

Document verified provider authentication, source credentials, Stalker MAC /
token / optional identity, Xtream query / path credentials, M3U origins,
local-sync pairing + HMAC, profile PIN, application proxy / DNS credentials,
storage, error handling, cancellation, tests, upstream comparison, and
limitations at OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`,
version `0.3.3`.

## Overview

OwnTV.Windows has no verified OAuth flow, cloud account, central password
manager, or application-level secret encryption. Provider credentials are
stored in local SQLite / SQLite `settings` fields when saving source
configuration. Do not confuse **DRM content protection** (refused) with
**transport / provider authentication** (implemented in limited forms).

| Integration | Verified authentication | Request form | Persistence |
|---|---|---|---|
| Xtream | `XtreamAccount.Username`, `Password`; server `Url`; `PreferHls`; optional `UserAgent`; optional Referer persisted. | `XtreamUrl.Account`, `XtreamUrl.Api`, `XtreamUrl.Live`, `Movie`, `Episode`, `Timeshift`, `TimeshiftPhpAlternate`; URL query username/password for `player_api.php`, `xmltv.php`, `timeshift.php`; path username/password for `live` / `movie` / `series` / `timeshift`. | `sources.username`, `sources.password`, `sources.url`, `sources.user_agent`, `sources.referer`, `sources.prefer_hls`; backup facts where verified. |
| M3U | No plain-M3U username/password field; user can embed credentials in URL; optional User-Agent; optional Referer; optional Xtream `get.php` link converted when `Xtream.IsXtreamAccountAsync`. | Local file read or HTTP GET; optional User-Agent; remote `Referer` not shown in `GetPlaylistResponseAsync`; stream headers are provider-specific. | `sources.url`, `sources.import_origin`, `sources.user_agent`, `sources.referer`; source URL may itself contain sensitive user info. |
| Stalker | MAC required in UI; optional `Login` / `Password`; `Token`; `SerialNumber`, `DeviceId`, `DeviceId2`, `Signature`; `UserAgent`, `Referer`; per-portal MAC; per-source fields. | `Cookie mac`, `token`; `Authorization Bearer`; `Referer`; `User-Agent`; `X-User-Agent`; `get_profile`; optional `do_auth` login/password query; `get_profile` identity query. | `epg.mac`, `stalker.mac.*`, `epg.token`, `epg.login`, `epg.password`, `epg.signature`, `epg.deviceId`, `epg.deviceId2`, `epg.serialNumber`, `epg.referer`, `epg.userAgent`; per-source `sources.*`. |

## Xtream authentication details

- `XtreamAccount`, `XtreamImportRequest`, `XtreamUrl`. `ServerUrl`, `Username`,
  `Password`, `PreferHls`, `UserAgent`, `Referer`. `SourceConnectionTester`
  generic Xtream test returns `Unsupported`, but Xtream client
  `IsXtreamAccountAsync`, `AccountStatusAsync`, `AuthOk` exist.
- `XtreamUrl.PathSegment` percent-encodes UTF-8 credentials for path segments;
  `Uri.EscapeDataString` query values. `XtreamUrl.Base`; no claim URLs are safe
  to display; `XtreamAccount` comments claiming logs / display safety conflict
  with actual persisted + URL credentials; actual verified SQLite wins.
- `XtreamAccountDetails.AuthOk`, `Status`, `ExpiryUtcMs`, `MaxConnections`,
  `ActiveConnections`, `Trial`, `HlsSupported`, `ServerTimeZone`. Import
  requires `AuthOk` before scheduling `Now`; `Later` schedules background only
  after initial priority selection according `SyncScopeChoice`; `Off` no check.
  `SyncRemainderAsync` checks `AuthOk`. No account expiration logic is inferred
  from `ExpiryUtcMs` alone; provider returns `AuthOk`.
- Password leading / trailing spaces are preserved in Xtream source add /
  re-add per committed test; `Username` trim; `ServerUrl` trim; `Password`
  not trim; editing blank Xtream password keeps current; source add blank
  password rejected. Password never printed in this Wiki.
- Optional `Referer`, `UserAgent`; `AppServices` saves blank UA / Referer as
  null; Xtream API `ReadStreamAsync` only adds User-Agent in shown code;
  playback receives UA / Referer only if `ResolvedPlayback` contains them;
  no universal per-source injection claimed.

## Stalker authentication details

### MAC and portal

`CanonicalizeMac`, `macBox`, `Mac`, `MacKey`, `StalkerMacKey`. UI requires
valid MAC; `SettingsView` rejects invalid; `StalkerPortalClient` sends trimmed
`mac`. `Cookie` base `stb_lang=en; timezone=Europe/London`, `mac`, `token`.
`BuildReferer`; `StalkerUris.BuildApiBase`. `PortalKey`, `StalkerMacKey`
normalization. Per-portal `_stalkerMacs`, `SaveStalkerMacAsync`,
`LoadStalkerMacsAsync`. `AppServices.SaveEpgSettingsAsync`, `UpdatePlaylistSourceAsync`
save per-portal MAC; per-source `mac` edit only saves when nonblank. Blank MAC
on re-add doesn't clear existing per-portal MAC. Blank `mac` on update leaves
old `_stalkerMacs`. No actual MAC value recorded.

### Handshake token

`StalkerPortalClient.EnsureTokenAsync`, `StalkerPortalClient.GetBodyAsync`.
`_options.Token` shortcut; `_token`, `_tokenExpires`, `TokenLifetime=30min`;
`_gate`; `InvalidateToken`. `BuildHandshakeUri` type `stb`, action
`handshake`. `js.token`. `BuildProfileUri`. `GetStringAsync` body-level auth
failure `IsAuthFailure`, retry once; HTTP `EnsureSuccessStatusCode` not retried
by shown retry wrapper; no token expiry claim beyond local `_tokenExpires`
because portal can invalidate earlier. On retry `GetBodyAsync` uses refreshed
`token`. `EpgSettings.Token`, `StalkerEpgOptions.Token`, `SaveEpgSettingsAsync`
can set / clear token; `SaveEpgSettingsAsync` calls `SaveAsync`, no claim token
is refreshed automatically while app runs unless `GetStringAsync` invalidates
body-level auth.

### Optional `do_auth`

If `Login` nonblank: `BuildDoAuthUri`, type `stb`, action `do_auth`, query
`login`, `password`, `device_id`, `device_id2`, `JsHttpRequest=1-xml`;
`Password` empty if null. `IsDoAuthAccepted`; JSON `js=false`; verified
fallback accepts plain text / invalid JSON except auth-failure markers. Rejection
`InvalidOperationException`. `GetProfileUri` `sn`, `device_id`, `device_id2`,
`signature`, `hd`, `auth_second_step`. `SerialNumber`, `DeviceId`, `DeviceId2`,
`Signature`. **Exact portal-side requirements vary; not claimed.**

## Local Sync pairing + request authentication

### PairingState

`PairingState`, `Begin`, `Stop`, `Validate`, `SessionSecret`, `ActivePin`,
`ExpiresAt`, `IsActive`, `HostingSecret`. Six-digit random PIN `000000..999999`;
`RandomNumberGenerator`; `DefaultLifetime=5min`; `MaxAttempts=5`; failed
attempts can close window; `FixedTimeEquals`; expired window clears PIN +
session; `Stop` clears. `HostingSecret` random 32 bytes hex, generated per app
service; process lifetime, not persisted secret in `PairingState`. Persistent
paired peer `paired_devices.secret`. `AppServices.BeginPairing`, `EndPairing`,
`PairAsync`, `Sync.PairAsync` where implemented; `HttpPairingClient`;
`PairDeviceWindow`, `LocalSyncView`, `SyncDevicesWindow`. No PIN value recorded.

### Signed requests

`HmacRequestSigner`, `IRequestSigner`, `SyncProtocol`. `HmacRequestSigner.Sign`;
canonical `METHOD|path?query|time|nonce|sha256(body)` according source summary;
query string excluded from canonical message in `Security` / signer verified
comments; `SignAsync`, `nonce` 32-character lowercase hex? `CreateNonce`
implementation verified by tests `HmacRequestSignerTests`; no detail invented.
`Authorization`, `X-*` header names are read from `SyncProtocol` /
`SyncEndpointHandler`, not guessed. `sync_nonces`, nonce replay; `paired_devices`;
`auto_sync_agreements`. `SyncEndpointHandler`, `LocalSyncServer`, `HttpAutoSyncTransport`.
`SyncProtocolMode.Core`, `SyncProtocolMode.Legacy`, `CorePayloadVersion`, `Version`.
No private key value shown. Local sync secrets are separate from Xtream /
Stalker / M3U provider credentials. Local pairing uses PIN for initial pairing;
subsequent requests use per-device secret + HMAC + nonce + time checks verified
in source / tests, no claim unencrypted HTTP is safe on untrusted networks.

## Application profile PIN

`Profile.IsKids`, `Profile.PinHash`; `PinGate`, `ProfileManager`, `PinPrompt`,
`PinGate` `Verify*`, `PinHash`; `ProfilePin`, `PinGateTests`, `ProfilePinTests`.
`SettingsLocked`, `VerifySettingsPinAsync`, `AppServices.ResetLocks`, `OnExit`;
PIN hash persisted, plaintext PIN not persisted by `ProfileManager` path;
exact hashing primitive not invented. Profile kids filtering + category PIN +
VOD locked categories are content-access controls in inspected source, not
provider authentication. No claim profile PIN encrypts SQLite.

## App-wide proxy + DNS authentication

`ProxyConfig.Enabled`, `Host`, `Port`, `Username`, `Password`, `Usable`,
`HasAuth`, `ToUri`, `ToMpvProxy`. App-wide HTTP proxy only; `http://`; username /
password URL-escaped in generated proxy URI. Proxy credentials saved via
`AppServices.SaveProxyAsync`, `SqliteNetworkSettingsStore`, `NetworkSettings`;
apply to `_playlistClient`, `_f2Client`, `_introClient`, `_sportsClient`, Xtream,
XMLTV, Stalker rebuild, MPV `http-proxy`. No SOCKS. Proxy password output
never included. `ProxyConfig` comments say generated proxy URI with credentials
must never be logged. `DnsConfig` has no credentials in verified record;
DNS-over-HTTPS `DnsWire.QueryDohAsync` uses POST no DNS auth field; custom DNS
server address itself can contain sensitive network information but no secret
field is added. No claim DNS-over-HTTPS provider auth beyond HTTPS transport.

## Source-specific headers

- `UserAgent`, `Referer`, `Xtream`, `M3U`, `Stalker`, `EpgFeed.UserAgent`;
  `PlaylistImportRequest.UserAgent`, `Referer`.
- `PlaybackRequest.UserAgent`, `Referer`, `HttpProxy`; `ResolvedPlayback`.
  `MpvPlayer` `user-agent`, `referrer`, `http-proxy`.
- M3U parser's `EXTVLCOPT`, per-entry HTTP headers, Kodi DRM key properties
  not applied; DRM key material explicitly not retained. No claim stream-level
  per-channel `Referer` / `User-Agent` is injected.
- `Referer` field persistence doesn't prove provider receives Referer on all
  requests. `XtreamClient` shown adds User-Agent only; remote M3U playlist
  download shown adds User-Agent only; Stalker adds Referer; playback receives
  Referer if resolver returns it.
- `DrmScheme`, `DrmPolicy`, `LicenseTypeProperty`, `LicenseKeyProperty`;
  `DrmPolicy.FromKodiProperty`, `DrmPolicy.Name`, `DrmPolicy.Parse`.
  `license_key` value isn't retained; `FromKodiProperty` returns null unless key
  is `license_type`, and `M3uPlaylistParser` retains only recognized / unknown
  scheme name, not key ids / key material. No DRM keys / licence URLs.
  Recognized non-`None` schemes are refused; verified `Unknown` name round-trip
  + external-player ordering discrepancies. `ClearKey`, `Widevine`, `PlayReady`,
  `FairPlay`, `Unknown` are scheme names only.

## Persistence + backup

- SQLite `sources`, `settings`, `paired_devices`, `profiles`, `sync_facts`;
  keys listed; `SqliteEpgSettings`, `SqliteSourceRepository`, `SqliteProfileRepository`,
  `SqliteSyncStateStore`, `SqliteNetworkSettingsStore`, `SqlitePlaylistPreferences`.
- No app-level encryption-at-rest is verified for local SQLite values. `.own`
  `OwnBackupPayloadCodec` encrypted backups are separate; `OwnTV.Backup.Own`
  `FormatConstants`, encrypted magic / PBKDF2; `ExportBackupAsync(password)`;
  `ImportBackupAsync(password)`; `ProbeBackupAsync`; password not stored in
  backup. OS user profile / disk encryption not asserted. **Sensitive backup
  contents are not rendered.**
- `F2BackupFacts` Xtream snapshot includes username / password / source URL /
  provider settings where verified. `CaptureF2SnapshotAsync`, `ApplyF2FactsAsync`.
  Source Xtream secrets can therefore leave device in backup or local sync only
  through verified backup / sync contracts; no claim encryption unless `.own`
  password-protected backup or signed / encrypted sync transport verified.
- `NetworkRedaction`, `AppLogger` diagnostic redaction; `XtreamAccount` /
  `ProxyConfig` comments; no real log read.

## Error handling

- Invalid required fields `ArgumentException`, `ArgumentNullException`,
  `InvalidOperationException`. Invalid portal scheme (`http` / `https` only),
  invalid MAC, invalid portal URL, blank stream command, missing Xtream auth.
- Provider auth rejected `AuthOk=false`, `IsAuthFailure`, `do_auth` false,
  `IsDoAuthAccepted=false`, `Access Denied`, `not authorized`, `not authorized`
  / `Access Denied`; Xtream `AuthOk=false`; Stalker messages verified in source
  are Portuguese runtime strings; no actual credential included.
- HTTP `HttpRequestException`, `response.EnsureSuccessStatusCode`, provider
  `401` / `403` propagated unless provider-specific `IsAuthFailure` body retry
  applies; no blanket conversion to `Unsupported`.
- Local sync version mismatch, invalid nonce, invalid HMAC, expired timestamp,
  unknown peer, pairing failure / expired PIN, repeated attempts; per-peer
  sync errors; `SyncReport`. No exact response body reproduced.
- Logs `AppLogger`, `ServiceErrors`, UI `SetStatus`, `ShowError`; no secrets.

## Cancellation

Provider auth HTTP accepts `CancellationToken`; cancellation is rethrown;
Stalker `_gate` releases; HTTP disposal; `HttpClient` disposal; local sync
background stop; source operations cancellation. `OperationCanceledException`
not interpreted as provider rejection. No implicit retry-on-cancellation.

## Tests

- `XtreamCatalogImporterTests`, `XtreamClientTests`, `XtreamCatalogParserTests`,
  `PasswordWithLeadingAndTrailingSpaces_IsNotTrimmed`,
  `SourceProviderUpdate_PreservesPasswordLeadingAndTrailingSpaces`,
  `ReAdd_UpdatesPasswordWithoutCreatingDuplicate`, `ProviderConfiguration_IsPersisted*`.
- `StalkerPortalSourceTests`, `StalkerEpgTests`; `Requests_PerformHandshakeWhenTokenIsMissing`;
  `ListChannelsAsync_MapsEpgKeysAndSendsMacAndToken`, auth retry tests;
  `StalkerPortalSourceTests`, `StalkerEpgTests`; `SourceConnectionTestStoreTests`.
- `StalkerCatalogImporterTests`, `StalkerSourceUnificationTests`,
  `StalkerVodTests`, `StalkerEpgTests`.
- `HmacRequestSignerTests`, `CoreProtocolTests`, `ProtocolFixtureTests`,
  `PairingState` tests in `Sync.Local.Tests`, `LocalSyncIntegrationTests`,
  `MergeEngineTests`, `SyncPersistenceTests`.
- `ProfileManagerTests`, `PinGateTests`, `ProfilePinTests`, `VodPinTests`,
  `KidsChannelQueryTests`, `VodKidsFilterTests`, `VodCategoryFilterTests`.
- `AssetFileStoreTests`, `OwnBackupPayloadCodecTests`, `F8InteropTests`.
- Full suite result in [Build and Testing](Build-and-Testing.md).

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `StalkerCredentials`, `StalkerAuthManager`, `StalkerClient`, `SourceEntity`, `StalkerSourceCredentials`, `StreamUrlResolver`. | `AddSourceForm`, Stalker MAC / identity fields, Core `StalkerClient`. | `StalkerEpgOptions`, `StalkerPortalClient`, `CatalogWriter`, `SqliteEpgSettings`. | Partially verified | Field names / source matching / token persistence differ; no full parity. | Real portal auth test. |
| Source Xtream auth | `XtreamClient`, `SourceEntity`, `SourceEditor`. | `Xtream`, `CatalogWriter`. | Same basic username/password. | Partially verified | Extra Windows fields may not all map; no encryption claim. | Real Xtream test. |
| Local sync auth | `LocalSync*`, `PairingState`, `Hmac*`, `PairedDeviceStore`, `LocalAutoSyncAuth`. | `LocalSync*`, `AddSourcePage` remote-fill maybe not source content. | `PairingState`, `HmacRequestSigner`, `SyncProtocol`, `LocalSyncServer`, `SyncCoordinator`. | Partially verified | Windows protocol modes + ports; no network safety claim. | Real OwnTV_Mobile / Core peer test. |
| Backup encryption | `.own`, backup password; `OwnBackupPayloadCodec`. | `.own` backup restore. | `OwnBackupPayloadCodec`. | Partially verified | No claim local DB encryption; pre-1.0 format differences. | Interop test. |

## Known limitations

- No real provider authentication, MAC handshake, `do_auth`, Xtream panel,
  M3U auth URL, remote XMLTV, or local OwnTV peer tested.
- No verified encrypted-at-rest local SQLite; sensitive fields are ordinary
  SQLite values in inspected persistence. Backup encryption doesn't change this.
- No claim every provider receives User-Agent / Referer / source credentials
  on every request; only verified request paths apply.
- No claim `GiveUpMs`, `Catchup*`, `Source.UserAgent`, `Source.Referer`, or
  provider extras are globally honored.
- No DRM authentication / licence acquisition; protected streams refused.
- No PIN recovery / PIN reblock test claimed; `PinGate`, profile locks inspected.
- No actual credentials, tokens, MACs, keys, passwords, private URLs, or logs
  included.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for source-level auth; Partially verified for provider runtime; secret
  contents intentionally not output.
- `src/OwnTV.Core/F2/Xtream.cs`; `src/OwnTV.Core/F2/NetworkConfig.cs`;
  `src/OwnTV.Core/Ports/Epg.cs`; `src/OwnTV.Core/Ports/ChannelFavorites.cs`;
  `src/OwnTV.Core/Ports/ProfilePin.cs`; `PinGate`; `ProfilePin`;
  `src/OwnTV.Core/Playback/DrmPolicy.cs`.
- `src/OwnTV.Infrastructure.Catalog/XtreamClient.cs`; `M3uPlaylistImporter.cs`;
  `src/OwnTV.Infrastructure.Stalker/StalkerPortalClient.cs`; `StalkerUris.cs`;
  `StalkerEpgOptions.cs`; `src/OwnTV.Infrastructure.Network`.
- `src/OwnTV.Infrastructure.Storage/SqliteSourceRepository.cs`;
  `SqliteEpgSettings.cs`; `SqliteNetworkSettingsStore.cs`; `SqliteProfileRepository.cs`;
  `SqliteSyncStateStore.cs`; `Migrations.cs`.
- `src/OwnTV.Sync.Local/PairingState.cs`; `HmacRequestSigner.cs`; `SyncProtocol.cs`;
  `SyncEndpointHandler.cs`; `LocalSyncServer.cs`; `HttpPairingClient.cs`;
  `HttpAutoSyncTransport.cs`; `SyncCoordinator.cs`; `Abstractions/Security.cs`.
- `src/OwnTV.Backup.Own/OwnBackupPayloadCodec.cs`; `FormatConstants.cs`.
- `src/OwnTV.Desktop.App/AppServices.cs`; `Views/SettingsView.xaml.cs`;
  `Views/PlayerView.xaml.cs`; `Views/MpvHost` not auth; `SourceConnectionTester.cs`;
  `StalkerPlaybackUrlResolver.cs`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`.

# Source Management

## Purpose

Document verified source listing, adding, editing, re-sync, scope, EPG, provider
configuration, source testing, filters, profiles, deletion, automatic refresh,
persistence, errors, cancellation, callers, tests, upstream comparison, and
limitations at OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`,
version `0.3.3`.

## Overview

Provider sources are persistent `Source` rows. `Source.Kind` verified `m3u`,
`xtream`, `stalker`. One source can contain Live TV + Movies + Series. Source
add / edit is exposed in `SettingsView`; `AppServices` performs persistence +
provider calls. `MainWindow` shell receives `CatalogChanged`. Source display
names can receive numeric suffix ` 2`, ` 3`, etc.; provider identity matching
is separate from display-name uniqueness. No source named `OwnTV` or provider
is created by default.

## Source fields

`Source.Id`, `Name`, `Kind`, `Url`, `UpdatedAtUtc`, `ImportOrigin`, `EpgEnabled`,
`EpgRefreshHours`, `EpgUseLogos`, `EpgLastSyncUtc`, `EpgStatus`, `EpgChannels`,
`EpgProgrammes`, `Username`, `Password`, `UserAgent`, `Referer`, `PreferHls`,
`CatchupDays`, `CatchupPreferHls`, `ServerTimeZone`, `GiveUpMs`, `SyncLive`,
`SyncMovies`, `SyncSeries`. `CatalogSourceDescriptor`, `CatalogWriter`.
`SourceCounts`, `CatalogCounts`. `SourceTestResult`, `ConnectionLimitInfo`,
`SourceConnectionTest`. No DRM key fields.

### `Source.Kind`-specific fields

- **M3U:** URL / file + `ImportOrigin`, User-Agent, Referer, `CatchupPreferHls`;
  channel-level catch-up / EPG / DRM fields; standalone EPG feeds; playlist
  preferences; name cleanup. `CatchupDays`, `CatchupCorrectionMin`, `CatchupType`,
  `CatchupSource`, `EpgChannelId`, `DirectSource`, `DrmScheme` originate per
  entry, not all source-editor fields.
- **Xtream:** `Username`, `Password`, `PreferHls`, `CatchupPreferHls`,
  `CatchupDays`, `ServerTimeZone`, `GiveUpMs`, `Referer`, `UserAgent`, source
  scope; Xtream EPG; `Catchup` + `CatchupDays` per live channel; `CatchupType`.
- **Stalker:** `Url`, `ImportOrigin`, `Username`, `Password`, `UserAgent`,
  `Referer`, source scope; `EpgSettings.Mac`, `SerialNumber`, `DeviceId`,
  `DeviceId2`, `Signature`, `Login`, `Password`, `Token`, `ChannelMap`,
  `StreamTemplate`, `UserAgent`, `Referer`; per-portal MAC. Source add MAC is
  required; source-specific and global Stalker settings interact in
  `OptionsForEpgSourceAsync`.
- **EPG standalone feeds:** `EpgFeed`, `EpgFeed.Id`, `Name`, `Url`, `UserAgent`,
  `LastSyncAtMs`, `LastError`, `SourceId`; source-linked vs unlinked;
  `epg.feed_refresh_hours`; `epg.portalUrl` etc. separate. Persistence
  `epg_feeds.sort_order`; `SqliteEpgFeedStore.MoveAsync`; no `EpgFeed.SortOrder`.

## Add source flows

### `SettingsView`

`SettingsView.OnAddSourceTypeHere`, `Render`, `AddSourceKindButton`, `AddSourceField`,
`AddSourceSectionHeader`, `AddSourceSyncRow`, `ReadSyncScope`, `ReadPlaylistRefresh`,
`AddPlaylistAsync`. Source kinds `xtream`, `m3u`, `stalker`. `AddSourcePage`
upstream terminology not Windows type name. `PickFile`, `OpenFileDialog`, local
`.m3u` / `.m3u8`. `IsValidPortalUrl`, `CanonicalizeMac`. `StartImport`,
`CancellationTokenSource`, progress. `Start Import`; at least one section
required for Xtream / Stalker; `SyncScopeChoice.Now`, `Later`, `Off`; per-kind
defaults in Windows Settings: Xtream `Now` unless changed; Stalker `Live=Now`,
`Movies=Later`, `Series=Later`; `m3u` doesn't show scope. Xtream `Live`, `Movies`,
`Series`; Stalker `Live`, `Movies`, `Series`. `PlaylistRefresh.Off`, `Startup`,
`Hours6`, `Hours12`, `Manual`, `ManualDays`; `makeDefault` M3U; `epgUrl` M3U.

### AppServices

- `ImportXtreamSourceAsync`, `ImportXtreamAsync`, `XtreamImportRequest`.
- `ImportPlaylistAsync`, `PlaylistImportRequest`, `M3uLibraryImportResult`;
  `XtreamM3uLink.Parse`; `Xtream.IsXtreamAccountAsync`.
- `SaveEpgSettingsAsync`, `ImportStalkerLibraryAsync`, `StalkerLibraryImportResult`.
- `ImportStalkerChannelsAsync`, `ImportStalkerVodAsync`, `ImportM3uVodAsync`.
- `EnsureStalkerSourceAsync`, `CatalogWriter.EnsureSourceAsync`.
- `ApplyXtreamSourcePreferencesAsync`, `PlaylistPreferencesStore.SetRefreshAsync`,
  `PlaylistPreferencesStore.SetDefaultSourceAsync`, rollback on preference
  failure for Xtream.
- `CatalogChanged`, `EpgChanged`, `ProgressChanged`, `QueueTrendingRefresh`.
- Source-specific `PlaylistPreferences`, `SourceFilter`, `NameCleanup`,
  `ChannelNameCleanupSettings`, `SqlitePlaylistPreferences`.

## Edit source

`SettingsView` per-source edit `UpdateSourceDetailsAsync`. `AppServices.UpdateSourceDetailsAsync`:

- `sourceId`, `name`, `url`, `importOrigin`, `mac`, `userAgent`, `referer`,
  `username`, `password`, `preferHls`, `catchupPreferHls`, `syncLive`,
  `syncMovies`, `syncSeries`, `CancellationToken`.
- Finds `Source`; `kind`.
- Calls `UpdatePlaylistSourceAsync`.
- **Actual `UpdatePlaylistSourceAsync` requires nonblank `name`; blank `url`
  becomes null; XML doc on `UpdateSourceDetailsAsync` saying blank name/address
  keeps current is contradicted by called code.** `name` trimmed by SQLite
  repository; `newUrl` trimmed if nonblank. `importOrigin`.
- Blank `userAgent`, `referer` → null; for Xtream blank `username` keeps
  existing; blank `password` keeps existing; password `""` not replace with
  null; `password.Length > 0 ? password : existing.Password`. Blank `mac`
  leaves MAC; blank `mac` doesn't clear.
- `PreferHls`, `CatchupPreferHls`, `CatchupDays`, `ServerTimeZone`, `GiveUpMs`
  preserved by `UpdateSourceDetailsAsync`; separate `SaveCatchupSourceAsync`
  can edit `CatchupDays`, `ServerTimeZone`, `GiveUpMs`, Referer,
  `CatchupPreferHls`. `GiveUpMs` no runtime consumer verified.
- `SaveScopeAsync`; `SaveProviderConfigAsync`; `SaveEpgConfigAsync`; EPG feed
  editing separate. `EpgFeeds.UpdateAsync`, `LinkAsync`, `MoveAsync`,
  `RemoveProgrammesAsync`, `RemoveAsync`, `RemoveBySourceAsync`.
- `needsResync` returned if URL / origin / provider changed, MAC changed for
  Stalker, Xtream account changed, scope turned on, `UpdatedAtUtc==default`.
- `CatalogChanged`.
- Per-source name / origin editing for `m3u`, `xtream`, `stalker`; no separate
  kind editing shown. Can't change `Source.Kind` through verified method.

## Re-sync

`ResyncSourceAsync(long sourceId,CancellationToken ct=default,bool removeMissing=false)`.

- `Source`, `NameCleanup`, `SourceResyncResult`.
- `removeMissing=true` requests stale removal; `removeMissing=false` no prune.
- `SyncScopeChoice.Off` source sections aren't fetched / shown; existing cache
  not claimed removed on `Off`. `Later` background `SyncRemainder` / `Sync*`
  methods. `SyncScopeChoice.Now` immediate.
- Dispatch `stalker`, `xtream`, `m3u`; invalid kind `InvalidOperationException`.
- `M3uSources`, `StalkerSources` source repair at startup. `LegacySourceMerge`.
- `XtreamCatalogRollback`, provider-specific error handling. No partial
  provider success across independently called sections claimed unless verified.
- `CatalogChanged`, `QueueTrendingRefresh`, `RegisterEpgFeedsAsync` for M3U
  verified. Xtream / Stalker `CatalogChanged` + `QueueTrendingRefresh`.
- `AppServices.RefreshDuePlaylistsAsync`, `PlaylistPreferences`, `Source.UpdatedAtUtc`.
- `RefreshDuePlaylistsAsync` only called at startup in `App.OnStartup`.
  `PlaylistRefreshMode.Off` skipped; `Startup` refreshed; `Hours6`, `Hours12`,
  `Manual` checked against `Threshold`; `ManualDays`. No verified recurring
  in-process scheduler. Manual re-sync always available.
- `Epg` refresh scheduling separate `RefreshDueEpgSourcesAsync`,
  `RefreshDueEpgFeedsAsync`; not provider catalog auto refresh.
- `CancelMeasurement`, source `_measurementCts`, `_lifetime`, UI tokens.

## Source test + connection measurement

`AppServices.TestSourceAsync`, `SourceConnectionTester`, `SourceTestResult`.
Verified `SourceTestResult.Ok` (`ExpiryMs`, `ExpiryText`, `Status`, `Trial`,
`ActiveConnections`, `MaxConnections`); `AuthFailed`; `Expired(ExpiryMs)`;
`Unreachable(Detail)`; `Unsupported(Detail)`. `ConnectionLimitInfo`,
`ProbeProgress`, `ConnectionProbeResult`, `ProbeStep`.
`SourceConnectionTester.TestAsync`:

- `m3u` → `TestM3uAsync`.
- `stalker` → `TestStalkerAsync`.
- `_` → `SourceTestResult.Unsupported`; **Xtream returns Unsupported.**
`TestM3uAsync` local file check; HTTP GET `ResponseHeadersRead`; reads up to
`ProbeBytes=1024`; requires `#EXTM3U`; non-success + error classify. `Classify`.
`TestStalkerAsync`, `StalkerUris.BuildAccountInfoUri`, `account_info`, expiry /
status / max connections; `IsValidMac`; per-portal MAC; `Expired`; `Ok`.
No source test mutates catalog per class comment; `AppServices.TestSourceAsync`
doesn't re-sync. `SourceConnectionTestStore` persists measurement / test state;
source `epg` fields separate.

`MeasureAsync`, `ConnectionProbeRun`, `HeldStream`, `CandidateUrlsAsync`,
`MaxCandidates=8`, `MaxStreams`, `ProbeBudget=120s`, `ProbeBytes=1024`,
`Connect`, `Probe`; samples up to verified candidates; `ConnectionLimitInfo`;
`SetIgnoreAsync`, `AppServices.SetIgnoreConnectionLimitAsync`,
`AppServices.MeasureSourceAsync`, `CancelMeasurement`. No claim real provider
ceiling. `SourceConnectionTester` says explicit cancellable second step.

## Source matching + ordering

`CatalogWriter.EnsureSourceAsync`; `CatalogWriter.FindXtreamSourceIdAsync`.
Matching verified:

- Xtream `kind`, `url`, `username`, `baseUrl`, `user`, `password` passed but
  password not match key; existing `password` updated. Source unique index
  `ux_sources_kind_url_account`.
- M3U `kind`, `url`, `username`, `name` if URL null; M3U `username` not set by
  `M3uPlaylistImporter`; `PreserveProviderConfig`. Source `Url`, `ImportOrigin`.
- Stalker `kind`, `url`, `username`, `name`; portal URL; `PreserveProviderConfig`;
  per-portal MAC separate. `CatalogWriter` `UNIQUE(source_id,name)`, source
  display name suffix.
- Source ordering `SqliteSourceRepository.ListAsync ORDER BY name,id`;
  `SourceCounts`; `SqliteCatalogStats`. `SqliteChannelQuery`, `SqliteVodQuery`
  channel / title ordering separate. `SortKey`, persisted `epg_feeds.sort_order`;
  `SqliteEpgFeedStore.MoveAsync`.
- Source ID stable; `ChannelId.SourceId`, `VodKey.SourceId`, `ChannelKey`,
  `EpgSourceId`, `Favorite`, `History`, `Progress` keyed with source-stable
  native IDs in verified paths.

## Filtering + profiles

- `SourceFilterStore`, `SourceFilterPreferences`, `CategoryNameFilter`,
  `CategoryVisibility`, `VodCategoryVisibility`, `sources.categoryRegex`,
  `sources.showHiddenCategories`, `CategoryNameFilter.Compile`; invalid regex
  handling according `CategoryNameFilter`; no deletion on filter change.
- `CategoryVisibility.ExcludedIdsAsync`, `AppendExclusion`; `VodCategoryVisibility`.
- `VodCategoryKeys`, `VodLockedCategories`, `PinGate`, `PinPrompt`,
  `UnlockedCategories`, `KidsOnly`, `AdultCategoryClassifier`, profile PIN,
  `SettingsLocked`, `VerifySettingsPinAsync`. Source listing itself isn't
  claimed PIN-locked; content category locks / settings locks apply where
  implemented.
- `ProfileManager`, `CurrentProfile`, `ProfilesChanged`, `ProfileId`; kids
  filtering; per-profile favorites / history / progress; per-source data
  shared across profiles. `CatalogWriter.ClearAsync`, `DeleteSourceAsync`
  source removal doesn't claim per-profile rows removed.

## Persistence

SQLite `sources`, `categories`, `channels`, `vod_titles`, `vod_episodes`,
`epg_programmes`, `epg_feeds`, `sync_facts`, `settings`. Source provider
credentials + network secrets verified in [Authentication](Authentication.md)
and [Data Persistence](Data-Persistence.md); no actual secrets output. `.own`
backup / local sync source-related facts separate. Source delete order +
retained per-profile facts verified. No claim source delete securely erases
freed SQLite pages, WAL history, backups, logs, provider accounts, or remote
peers.

## Error handling

- `ArgumentException`, `ArgumentNullException`, `InvalidOperationException`,
  `FormatException`, `HttpRequestException`, `JsonException`, `SqliteException`,
  `OperationCanceledException`. `Error.SourceMissing`, `Error.SourceKind`,
  `Error.NoOrigin`, `Error.OriginUnavailable`, `Error.StalkerImportPortal`;
  exact key for MAC rejection in `SettingsView` is `Settings.Playlists.Add.MacInvalid`.
- Invalid Xtream server / username / password / account rejected. Xtream
  import failure rollback; M3U failed created source cleanup; Stalker verified
  partial semantics. No claim external provider side effects rollback.
- `SetStatus`, `ShowError`, `AppLogger`, `ServiceErrors`, `MessageBox`, `UiProgress`.
- `CancellationToken`; `CatalogImportSession.Dispose`; `XtreamCatalogRollback`;
  cancellation in provider + SQLite; no cancellation-as-success.

## Callers + tests

Callers `MainWindow`, `SettingsView`, `SourceConnectionTester`, `App.OnStartup`
startup re-sync, `App.RunCliAsync --reimport-stalker`, `ProtocolProbe`, tests.
`SettingsView.AddPlaylistAsync`; `UpdateSourceDetailsAsync`; `SaveCatchupSourceAsync`;
`LoadCatchupSourcesPanelAsync`. `MoviesView`, `LiveView`, `GuideView`, `SportsView`
consume `CatalogChanged` but don't construct infrastructure. Relevant tests
`XtreamCatalogImporterTests`, `XtreamClientTests`, `M3uPhase3Tests`, `M3uVodTests`,
`StalkerCatalogImporterTests`, `StalkerSourceUnificationTests`, `SourceResyncTests`,
`SourceScopeTests`, `SourceFilterTests`, `SourceCountsTests`, `CatalogStorageTests`,
`CatalogWriterDeleteSourceTests`, `PlaylistEditAndPruneTests`, `PlaylistPreferencesTests`,
`ProfileManagerTests`, `VodPinTests`, `KidsChannelQueryTests`, `ConnectionProbeRunTests`,
`SourceConnectionTestStoreTests`. Full suite result in [Build and Testing](Build-and-Testing.md).

## Upstream comparison

| Upstream Core `core-1.0.72` `SourceEditor` | Upstream Mobile `AddSourceForm`, `AddSourcePage`, verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Per-source name/origin, provider, UA/Referer, Xtream credentials + prefer HLS + catch-up HLS, scope; `needsResync`. | Same source kinds; per-section `SyncScopeChoice`; optional remote fill / backup / existing sources; Core fields. | `UpdateSourceDetailsAsync`, `UpdatePlaylistSourceAsync`, per-source fields + scope; blank-value actual behavior differs from XML doc. | Partially verified | Not all Mobile / Core source add routes; blank name/address contradiction; `GiveUpMs` no runtime; Xtream test difference. | Real source edit tests for blank fields. |
| Auto refresh | `PlaylistRefresh`, `AutoRefresh` startup + foreground + WorkManager; `PlaylistAutoRefresh`. | `PlaylistRefresh`, `RefreshDuePlaylistsAsync`, startup only. | Partially verified | Windows scheduler weaker; no verified recurring timer. | Long-running scheduler test. |
| Source testing | `ConnectionMeasurementWorker`, `ConnectionProbeRun`, `SourceEditor`. | `SourceConnectionTester`, Xtream `Unsupported`, M3U / Stalker, `MeasureAsync`. | Partially verified | Xtream generic test unsupported; exact error variants differ. | Real provider test. |
| Source sync | `SyncManager`, `CatalogSyncScheduler`, per-kind syncers, `SyncContentTypes`. | `ResyncSourceAsync`, `XtreamCatalogImporter`, `M3uPlaylistImporter`, `Stalker*`, `SyncScope`. | Partially verified | Prune + concurrency + scheduling differences. | Provider comparison. |

## Known limitations

- Blank name/address XML doc conflicts with actual `UpdatePlaylistSourceAsync`;
  source editing must follow verified runtime code.
- `GiveUpMs`, `Catchup*`, `ServerTimeZone`, `Referer`, `UserAgent`,
  `PreferHls`, `CatchupPreferHls`, `CatchupDays`, `SyncScope` apply only on
  verified provider / query paths; no blanket claim.
- Xtream source test returns `Unsupported`; M3U / Stalker testing doesn't prove
  actual streams play. No real provider tested.
- `CatalogSourceDescriptor.PreserveProviderConfig`, passed by
  `M3uPlaylistImporter`, prevents re-import provider overwrites; don't infer
  all source fields are re-saved.
- `Source.SyncLive` / `SyncMovies` / `SyncSeries` can hide + skip fetching;
  no automatic deletion on `Off`.
- Full Core / Mobile source-add parity **Unknown**; no extra pages created
  without evidence. `HeroVersions`, `SourceConnectionTester.Xtream`, `GiveUpMs`
  are verified limitations not implemented / consumed.
- No credentials, tokens, MAC, private URLs, real source data, or logs shown.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named source fields / calls / tests; Partially verified for real provider.
- `src/OwnTV.Core/Domain/Domain.cs`; `Vod.cs`; `SyncScopeChoice.cs`.
- `src/OwnTV.Core/Ports/{Repositories,Queries,IPlaylistImporter,Epg,VodPorts,SourceConnectionTest,PlaylistPreferences,ISourceFilterStore,ProfilePin}.cs`.
- `src/OwnTV.Core/F2/Ports.cs`.
- `src/OwnTV.Infrastructure.Storage/{CatalogWriter,CatalogImportSession,SqliteSourceRepository,SqliteCatalogStats,SqlitePlaylistPreferences,SqliteSourceFilterStore,SqliteSourceConnectionTestStore,SqliteEpgFeedStore,SqliteEpgSettings,SqliteVodWriter}.cs`.
- `src/OwnTV.Infrastructure.Catalog/{M3uPlaylistImporter,M3uSources,XtreamCatalogImporter,StalkerCatalogImporter,StalkerSources,StalkerVodImporter,LegacySourceMerge}.cs`.
- `src/OwnTV.Desktop.App/{AppServices,SourceConnectionTester}.cs`; `Views/SettingsView.xaml.cs`; `Views/MainWindow.xaml.cs`; `Views/PinPrompt.cs`.
- `src/OwnTV.Application/Profiles/{ProfileManager,KidsChannelQuery}.cs`.
- `src/OwnTV.Infrastructure.Storage/XtreamCatalogRollback.cs`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/java/tv/own/owntv/core/repository/SourceEditor.kt`, `SourceEditorTest`, source repository / sync.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src/main/java/tv/own/owntv/mobile/ui/setup/AddSourceForm.kt`, `app/src/main/java/tv/own/owntv/mobile/ui/screens/settings/AddSourcePage.kt`, `README.md`, `gradle/libs.versions.toml`.

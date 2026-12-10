# Known Differences

## Purpose

Summarize verified implementation differences between OwnTV.Windows, upstream
OwnTV_Core `core-1.0.72`, and upstream OwnTV_Mobile at verified commit
`04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, without claiming full parity or
treating **Unknown** as absence. Central table:
[Feature Parity Matrix](Feature-Parity-Matrix.md). Limitations not parity
differences: [Known Limitations](Known-Limitations.md).

## Source identification + status

- **OwnTV.Windows:** `ruievmonteiro/OwnTV.Windows`, version `0.3.3`, commit
  `218de57d3ce244249932bf09d3dd0048e02dea30`, verification **Verified** for
  cited source / tests; **Partially verified** for real runtime + upstream.
- **Upstream Core:** `ahXN00/OwnTV_Core`, tag `core-1.0.72`, commit
  `2f5ff5368fd9218511a7632f44a3a97847aca359`, verification **Verified** exact
  tag; per-feature upstream comparisons often **Partially verified**.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit
  `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, verification **Verified** checkout;
  no OwnTV.Windows-pinned Mobile SHA; per-feature comparisons **Partially
  verified** unless stated **Unknown**.
- **Statuses:** Verified / Partially verified / Inferred / Unknown / Planned.

## Architecture + persistence

| Area | Upstream Core + Mobile | OwnTV.Windows | Verified difference |
|---|---|---|---|
| Framework | Kotlin + Android; Compose; Koin; Room; Android WorkManager; `player-core`. | C#; WPF + Windows Forms; manual `AppServices`; SQLite `Microsoft.Data.Sqlite`; `Dispatcher`; `HwndHost`. | Platform + framework, not feature-equivalence. No WinRT / Media Foundation. |
| Source projects | `core`, `player-core`, Android shell. | `OwnTV.Core`, `OwnTV.Application`, infrastructure, `OwnTV.Player.Mpv`, `OwnTV.Desktop.App`, `OwnTV.Sync.Local`, `OwnTV.Backup.Own`. | No source-compatible project mapping. |
| Persistence schema | Room `OwnTVDatabase`; Core `Database v57`, Backup v28 in tag changelog. | SQLite `PRAGMA user_version=20`; 26 tables; no ORM. | No Room→SQLite conversion; no numeric schema equivalence; current formats inspected separately. |
| Migration policy | Upstream Core migrations `EpgMigration`, `Sync`, schema snapshots. | `Migrations.All` versions 1–20; forward-only; one transaction; no verified automatic backup. | No claim shipped Windows migration edited; append-only instruction. Pre-1.0 project policy doesn't equal runtime compatibility. |
| Source / provider fields | Core `SourceEntity` + provider extras + `StreamHeaders`, `DrmConfig`, `ManifestType`, `HlsSupport`, `MaxConnections`, `Catchup*`, `Sync*`. | Verified `Source`, `CatalogSourceDescriptor`, channel + VOD fields; no `StreamHeaders` per-channel; only `DrmScheme`. | Field set + provider extras differ. No invented missing field. |
| Catalog identity | Core `remoteId`; `sourceId`; `MediaType`; per-kind Movie / Series; stable remote keys; `nativeId`; `CustomizeKeys`. | `ChannelId`; `VodKey`; `native_id`; `kind`; provider-specific `m:`, `series:`, `movie:`, `s:`, `m:`, `stalker`, `xtream`, `e:`. | Same intent, different key schemes. No claim key migration. |
| `CatalogWriter` vs `SyncSupport` | `SyncSupport`, `BulkInsertHelper`, `SyncScope`, per-kind adapters, `CatalogSync*`. | `CatalogWriter`, `CatalogImportSession`, `SqliteVodWriter`, `CatalogSourceDescriptor`. | No verified hash-diffed “unchanged rows skipped” in Windows; inspected writes upsert incoming. |

## Source + integration differences

### Xtream

- Core `XtreamSyncer` verified per-category fallback when bulk list truncated /
  errored; `categoriesMissingFromBulk`, `sliceByCategory`, `pruneAfterFallback`,
  per-category `category_id`, `remoteIds`, `backfillIncomplete`. Windows
  `XtreamCatalogImporter` reads bulk `get_live_streams`, `get_vod_streams`,
  `get_series`; no verified per-category fallback.
- Core Xtream phases run concurrently with `PHASE_CONCURRENCY`; Windows
  `ImportLiveAsync`, `ImportMoviesAsync`, `ImportSeriesAsync` run in caller
  sequence in `ImportAsync`, with background `SyncRemainderAsync` sections.
- Core Xtream `Source` `HlsSupport`, `MaxConnections`, `maxConnectionsProbedAt`,
  `ServerTimeZone`, `catchup*`, `sync*`; Windows `Source` doesn't include
  `HlsSupport`, `MaxConnections`, `maxConnectionsProbedAt`. `XtreamAccountDetails`
  reads `HlsSupported`, `MaxConnections`, `ActiveConnections`, `ServerTimeZone`,
  but Windows `XtreamCatalogImporter` shown only uses server timezone / status
  subset. No claim `MaxConnections` persisted on Windows source.
- Core stable upsert + `remoteId` + local id + hash diff vs Windows `ON CONFLICT`
  + stable `native_id`, no verified unchanged-row skipping.
- Core prune scope can be per-category / per-kind + catalog-shrink protection;
  Windows Xtream `ShouldPrune`, `PruneTitleSectionAsync`, `PruneLiveAsync`,
  source-wide kind section checks; exact incoming completeness differs. No claim
  `removeMissing` always prunes.
- `SourceEditor` `GiveUpMs`, `CatchupPreferHls`, `PreferHls`, `Referer`,
  `UserAgent`, `ServerTimeZone`, `Sync*`, `Source`; Windows `GiveUpMs`
  persisted + clamped + backed up in verified paths but **no verified runtime
  consumer**. Xtream `CatchupCorrectionMin` not Xtream. `CatchupSource` /
  `CatchupType` source vs channel distinction. `CatchupDays`.
- `XtreamClient` `XtreamUrl`, `XtreamM3uLink`, output formats `.ts` / `.m3u8`,
  `movie`, `series`, `timeshift`, `timeshift.php`, `get.php`; Core `XtreamUrl`
  rules in tag `core-1.0.72`. No claim `XtreamUrl.Xmltv` called.
- Source testing differs `SourceConnectionTester.TestAsync` returns `Unsupported`
  for Xtream; Xtream `IsXtreamAccountAsync` exists. Core `ConnectionMeasurementWorker`
  not claimed identical.

### M3U

- **Explicit `live` source-comment narrowness, verified in Windows + Core
  source:** `M3uEntry.IsVod` comment says explicit `live` always wins but
  implementation checks `IsSeries`, `type` / `tvg-type` `vod` / `movie`, then
  untagged progressive / movie-group classification only when both type fields
  are null. Explicit `live` `type` / `tvg-type` blocks untagged progressive but
  contradictory VOD / series tags still win. Upstream Core `core-1.0.72`
  `M3uParser` has corresponding conditions + `M3uVodByExtensionTest`. No
  silently substituted Core version; verified explicit-live case isn't a
  Windows-vs-Core difference.
- Core `M3uSyncer` synthesizes stable key `name|group`, `tvg-id`, duplicates
  `#n`, per-type categories + `remoteId`, `tvg-chno`, `sortOrder`, `tvg` etc.;
  Windows uses `tvg-id#{lowercase-hex(SHA256(url).AsSpan(0,8))}` /
  lowercase-hex(SHA256(url).AsSpan(0,8)) for live keys and separate M3U VOD
  `m:` / `series:` / `e:` SHA256 stable keys. No claim compatibility.
- Core `EXTVLCOPT`, `KODIPROP`, `StreamHeaders`, `DRM`, `ManifestType`, per-
  channel User-Agent / Referer / stream templates according verified Core
  `M3uSyncer`; Windows `M3uPlaylistParser` reads verified EXTINF / EPG /
  catch-up / `DRM scheme only`, no key; no verified per-channel `EXTVLCOPT`
  headers. `DrmPolicy`.
- Core per-kind `Prune*`, `M3uReclassifiedLive`, `M3uVodResort`, `M3uVodBy*`,
  `M3uTruncatedKeyRescue`, `M3uEpisodeName`, `M3uReclassified*`, `M3u*`
  upstream test cases; Windows verified regex + classification + `PruneAsync`.
  `PruneTitleSectionAsync` is Xtream. No claim all upstream rescue /
  reclassification logic ported. `M3uSources` repair only verified source
  unification.
- `Catchup`, `CatchupType`, `CatchupSource`, `CatchupDays`, `CatchupCorrectionMin`,
  `CatchupPreferHls`. `CatchupPreferHls` not passed to `CatchupUrl.ForM3u`.
  `CatchupType` provider-dependent; no claim `flussonic-mp4` generated output;
  `Flussonic` verified shape checks. `CatchupType` values verified include
  `append`, `shift`, `timeshift`, `default`, `flussonic*`, `xc`, `xtream`.
- XMLTV `url-tvg`, `x-tvg-url`, `EpgFeeds`, `EpgAutoMatcher`; Windows registers
  feeds but no auto match verified. `EpgFeed` shared ordered list + source links;
  persistence `epg_feeds.sort_order`.
- `content://`, Android local file, `.m3u8` content sniffing not supported.
  Windows local `.m3u`, `.m3u8`, `file://`, HTTP(S); `OpenFileDialog`.

### Stalker

- Core `StalkerSyncer` verified per-genre live fallback + `get_all_channels`
  completeness + `get_all_channels` truncation checks + `sliceByCategory` /
  `fetchPage` + concurrency + `AdaptivePortalLimiter`, `PortalCeilingStore`;
  Windows `StalkerCatalogImporter` uses `get_all_channels`, `get_genres`, no
  verified per-genre live fallback or adaptive portal ceiling.
- Core `syncPagedCatalog`, per-category `get_ordered_list`, `get_categories`,
  `get_series_info`, `get_vod_info`, `is_series`, `syncSeriesFromFilms`,
  `syncSeriesInFilms`, `showsInFilmCatalogue`, `split`, `MaxPage`, `Concurrency`
  verified upstream. Windows `StalkerVodSource` per-category `get_ordered_list`,
  `get_categories`, `MaxPageConcurrency=8`, `MaxPagesPerCategory`, `is_series`
  `VodKind.Series` reclassification in parser. No claim full `is_series`
  series-in-films orchestration ported. `StalkerVodSource` `ListAllAsync`
  returns no episodes; episodes lazy. No claim episodes aren't read at all
  upstream; Core says lazy.
- Stalker auth `StalkerClient`, `StalkerAuthManager`, `StalkerCredentials`;
  Windows `StalkerPortalClient`, `StalkerEpgOptions`; token `30min`, body auth
  retry once, optional `do_auth`, `get_profile`; serial + device + signature +
  login/password. No claim all Core auth options shown in Windows playback.
  `mac`, `ChannelMap`, `StreamTemplate`, `UserAgent`, `Referer`, `Token`.
- Core `StreamUrlResolver`, `CmdCandidates`, `FallbackCmd`, `strip ffmpeg`;
  Windows `StalkerPortalSource.ResolveStreamUrlAsync`, `StalkerVodSource.ResolveStreamUrlAsync`,
  `VodPlaybackUrlResolver`, `StalkerPlaybackUrlResolver`. Live `stalker:` vs
  VOD `stalkervod:`. `create_link`, type `itv` / `vod` / `series`.
  Single-use refresh + reconnect + fresh `create_link`.
- Core `adoptPortalXmltvUrl`, XMLTV adoption + `EpgMatcher`, `EpgAutoMatcher`,
  `Match`, `Review`, `ChannelMap`, `Catchup`, `CatchupDays`, `CatchupType`,
  `CatchupSource`, `CatchupCorrectionMin`, `EpgChannelId`; Windows no verified
  XMLTV adoption, auto matching, or `Channel.Catchup*` population shown in
  `StalkerCatalogImporter`. `Programme.CatchupUrl` is independently populated
  by `StalkerEpgParser` when provider fields `catchup`, `catchup_url`, `url`,
  `catchup-url`, or `properties.url` are present; it isn't claimed always
  populated. `GuideView` can play `Programme.CatchupUrl`, while in-player
  `CatchupResolver` separately checks `Channel.Catchup`. `PlayerView.UpdateCatchupAvailabilityAsync`
  can enable controls without `CatchupResolver` returning output.
  `StalkerEpgTests.Parser_ReadsProgrammesAndCatchupVariants` verifies catch-up
  variants, not full matching.
- Core `EpgSyncScheduler`, `EpgSyncWorker`, `CatalogBackfill`, `AutoRefresh`;
  Windows EPG `RefreshEpgAsync`, standalone `EpgFeed`, startup-only scheduler;
  no recurring provider refresh verified. `EpgSyncStatus`. `StalkerEpgMappingException`.
- No rendered or real portal comparison; runtime differences **Unknown** where
  not inspected. No claim `MAC` / `Mac` source global + per-portal precedence
  applies to `StalkerPlaybackUrlResolver` beyond verified `_macForPortal` +
  global `Mac`; per-source provider fields not all passed.
- `GiveUpMs`, `CatchupDays`, `CatchupPreferHls`, `CatchupType`, `CatchupSource`,
  `CatchupCorrectionMin`, `Referer`, `UserAgent`, `PreferHls`, `ServerTimeZone`
  aren't claimed Stalker-populated. No DRM. No claim Signature semantic.

### EPG + XMLTV + playback

- `EpgAutoMatcher`, `EpgMatcher`, `Match`, `Review`, `Match EPG`, `Auto-match`
  upstream Core `core-1.0.72` + Mobile; no matching UI / persistence call
  verified in Windows relevant inspection. `Channel.EpgChannelId`, `ChannelMap`,
  `native_id` key can match only explicit keys. No name-based matching claimed.
- Standalone `XmltvEpgSource` reads `programme`, `title`, `desc`, `start`, `stop`,
  `channel`, `ParseStamp`, `FeedDedupe`, `EpgPriority`. No `<channel>`, `<icon>`,
  `<category>`, `<episode-num>`, `<sub-title>`, `<language>`, `<rating>`, `<x-*>`
  claimed. `CatchupUrl` not read from XMLTV in shown source. `DtdProcessing.Ignore`; `XmlResolver=null`. No external entity.
- `EpgPriority`, `SortOrder`, `EpgFeed`, `EpgSourceOrder`, `EpgSourceMerge`,
  `FeedDedupe`, `EpgDedupe`, `EpgShift`, `EpgMatcher`, `EpgRepository` upstream;
  Windows verified `EpgPriority`, `FeedDedupe`, `SqliteEpgFeedStore`, `EpgFeed`.
  `PlayerView.LoadEpgAsync` uses `StreamAsync`, not `EpgPriority`; `GuideView`
  `ListAsync` uses `EpgPriority`.
- `EpgRetention`; Windows `SqliteEpgStore.RetentionMs=7 days`. No claim
  historical archive retention; `ArchiveGuidePlan` + Xtream schedule separate.
- `GuideView` verified grid + days + `DayPicker`; no verified On Now / Grid /
  Timeline shapes in Windows; Mobile README lists three shapes upstream.
  `Profile` per-profile Guide category in Core release notes not claimed Windows.
- `MpvPlayer`, `MpvStartLadder`, `LiveReconnectPolicy`, `PlaybackCapabilities`;
  no second engine. `PlaybackCapabilities.SupportsDrm=false`. No claim PiP,
  Multiview, SoundOnly, `DockedMiniPlayer`, `MiniPlayer`, `SleepTimer`, `Cast`,
  `SubtitleFolder`, `LocalSubtitles`, `Skip` details beyond `SkipSegment`.
  `SkipSegment`, `TheIntroDb`, verified optional read-only skip. `Subtitles`.
- **External player ordering discrepancy** verified; no claim in-app `MpvPlayer`
  DRM check runs before `LaunchExternalPlayer`. No DRM key. No rendered test.
- `Source.UserAgent`, `Referer`, `PreferHls`, `CatchupPreferHls`, `Catchup*`,
  `DrmScheme`, `CatchupCorrectionMin`, `CatchupType`, `CatchupSource`, `CatchupDays`
  apply only verified per-provider paths; not universal. `Referer`, `UserAgent`
  `PlaybackRequest`, `ResolvedPlayback`, `Mpv` `referrer`, `user-agent`.
- `CatchupResolver`, `CatchupUrl.ForM3u`, `CatchupUrl.ForXtream`,
  `CatchupUrl.TimeshiftPhpAlternate`, `XtreamUrl.Timeshift`, `CatchupJumps`,
  `ArchiveGuidePlan`; no invented Stalker timeshift. `GuideView` uses stored
  `Programme.CatchupUrl`; in-player uses `CatchupResolver`. `OnGuideCatchup`
  doesn't pass source UA / Referer. `CatchupPreferHls`. `GiveUpMs`.
- `Source` `Epg` `EpgSettings`, `SourceConnectionTest`, `EpgFeed`. `SqliteEpgSettings`
  `Mac`, `Login`, `Password`, `Token`, `Signature`, `DeviceId`, `DeviceId2`,
  `SerialNumber`, `Referer`, `UserAgent`. No secrets output.

## Synchronization + backup

- Provider re-sync != Local Sync. Core `CatalogSync*` + provider `Syncer`s;
  Windows `ResyncSourceAsync`, `SyncCoordinator`. No claim provider streams are
  exchanged in local `.own`. `SyncScopeChoice`. `SyncScope`. `removeMissing`.
- `AutoRefresh` verified Core startup + foreground + scheduler; Windows
  startup-only + manual + `DispatcherTimer`. `EpgRefresh`, `PlaylistRefresh`.
  `Source.UpdatedAtUtc`, `EpgLastSyncUtc`, `LastSyncAtMs`. No recurring
  Windows provider scheduler verified. `Manual`, `Startup`, `Hours6`, `Hours12`,
  `ManualDays` thresholds. `Off`, `Now`, `Later`, `Now`, `Later`, `Off`.
- `SyncProtocol`, `SyncProtocolMode`, `SyncPreferences`, `SyncSections`,
  `SyncScope`, `F2BackupFacts`, `CoreBackupJson`, `OwnBackup`, `.own`, `AssetFileStore`.
  `CorePayloadVersion`, `Version`, `CoreDefaultSections`, `CoreDefaultGapMs`,
  `SyncProtocol.CoreManualPort`, `CoreAutoSyncPort`. No claim full protocol
  field parity. `SyncCoordinator` `Merge`, `MergePolicy`. Real peer test **Unknown**.
- `CatalogWriter.ClearAsync`, `DeleteSourceAsync`, `SqliteVodWriter.DeleteSourceAsync`,
  `AppServices.DeleteSourceAsync`, per-profile retention. No claim source
  deletion securely erases backups / remote peers / logs / WAL / profile facts.

## Source / project scope

- OwnTV.Windows is only active project; OwnTV_Core + OwnTV_Mobile independent
  third-party GPL-3 references, not owned / maintained. No upstream source
  copied into this Wiki. **No project `LICENSE` at inspected OwnTV.Windows
  commit**; don't infer. `THIRD_PARTY_NOTICES`, `GPL-3 Attribution`.
- No private URLs / credentials / tokens / source data. No claim release
  artifact / installer / package / cloud service. `UpdateDistribution.UpdatesEnabled=false`.
- **Planned / not implemented verified:** `HeroVersions`; no `VersionCount`,
  `Versions`, version data, click. Other `ToDo` items not automatically imported
  as complete roadmap; inspect source. No ADRs.
- **Unknown** full upstream details not read, provider-specific variants,
  rendered parity, real runtime, full scheduler, full matching, full backup
  interoperability, full player feature parity, full test matrix, full disposal
  audit, full keyboard inventory, full localization, full cache retention,
  full release packaging. No placeholder pages.

## Known limitations + remaining work

Per row in Feature Parity Matrix. Concrete verified limitations:
`HeroVersions`, `GiveUpMs`, `CatchupPreferHls`, `CatchupCorrectionMin`,
`CatchupType`, `CatchupSource`, `CatchupDays`, `SourceConnectionTester.Xtream`,
M3U explicit `live` source-comment scope, external DRM ordering, source update
blank-value doc
contradiction, `XtreamClient` comment contradiction, `PlayerView` EPG priority,
Kids EPG key filtering, no auto match, no recurring scheduler, no DRM, no full
XMLTV, no real test. Remaining work must be confirmed separately; no claim
approved implementation. See [Known Limitations](Known-Limitations.md).

## Source references

- **Repository + version:** `ruievmonteiro/OwnTV.Windows`, `0.3.3`, commit `218de57d3ce244249932bf09d3dd0048e02dea30`.
- Windows `src/OwnTV.Core`, `src/OwnTV.Application`, `src/OwnTV.Infrastructure.*`,
  `src/OwnTV.Player.Mpv`, `src/OwnTV.Desktop.App`, `src/OwnTV.Sync.Local`,
  `src/OwnTV.Backup.Own`, `tests`, `Migrations`, `AppServices`, `Catalog*`,
  `Xtream*`, `M3u*`, `Stalker*`, `Epg*`, `PlayerView`, `MpvPlayer`, `README`,
  `THIRD_PARTY_NOTICES`, `ToDo`, `AGENTS`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `XtreamSyncer`, `M3uSyncer`, `StalkerSyncer`, `SyncSupport`, `SyncManager`, `AutoRefresh`, `CatalogSyncScheduler`, `Epg*`, `Catchup*`, `DrmPolicy`, `SourceEditor`, `OwnBackup`, `CHANGELOG`, `LICENSE`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `AddSourceForm`, `AddSourcePage`, `PlayerScreen`, `GuideViewModel`, `EpgSourcesViewModel`, `LocalSync*`, `More`, `Movies`, `Series`, `README`, `LICENSE`, `gradle/libs.versions.toml`.
- No rendered test; full automated suite result only as recorded in [Build and Testing](Build-and-Testing.md).

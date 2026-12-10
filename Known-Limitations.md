# Known Limitations

## Purpose

Record verified incomplete functionality, discrepancies, unsupported features,
unknowns, testing gaps, source contradictions, upstream gaps, operational
constraints, and follow-up work at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`. **Unknown** isn't
proof absence / presence. No application source was changed.

## Verification baseline

### Actually run for this task

- `dotnet build OwnTV.Windows.sln -c Debug --nologo` — **succeeded**, `0`
  warnings, `0` errors. Command shown in Build and Testing uses verified repo
  command; this task ran `dotnet build OwnTV.Windows.sln -c Debug --nologo`.
- `dotnet test OwnTV.Windows.sln -c Debug --no-build` - **passed**, `414`
  succeeded, `0` failed, `0` skipped, seven test projects; duration `6s 848ms`.
  No test result inferred.
- `git status`, Git commit / remote / tag inspection; Core remote tag
  `core-1.0.72` verification; temporary read-only checkout at exact tag; Mobile
  checkout commit verification; no real app / provider test.
- Source inspection + test inspection + repository docs. Full automated test
  passing doesn't prove rendered / real-provider / real-device parity.

### Not run

No real Xtream panel, M3U remote / local playlist playback, Stalker / Ministra,
XMLTV provider, stream playback, DRM, EPG live fetch, catch-up, recording,
download, local OwnTV peer, `.own` interop with actual Core / Mobile, rendered
WPF, accessibility, keyboard, mouse, fullscreen, localization / layout, real
scheduler, packaging / installer, update, publish, cloud release. No build from
clean checkout without local `native/mpv/x64/mpv-2.dll`; local build used an
existing ignored DLL. No `mmdc`, `sqlite3`, Mermaid renderer, full call-graph
tool, package vulnerability audit. No application build change requested; no
commit / push.

## Verified limitations in OwnTV.Windows

### Product / project

1. **Not complete parity.** `README` current focus + “some functionality still
   not fully implemented”; no claim full OwnTV_Mobile / OwnTV_Core parity.
   `Feature Parity Matrix` keeps Unknown cells.
2. **No OwnTV.Windows `LICENSE`.** No project-root `LICENSE`, `COPYING`, or
   project `CHANGELOG` at inspected commit. Can't infer OwnTV.Windows licensing
   from OwnTV_Core / OwnTV_Mobile GPL-3. No legal conclusion beyond recorded
   attribution. See [GPL-3 Attribution](GPL-3-Attribution.md).
3. **No ADRs.** No ADR directory / individual ADRs in repo. Initial Wiki had
   placeholder `Home.md`; incomplete prior Wiki pages contained no ADRs. No
   minor ADRs created. `ADR Index`.
4. **Update distribution disabled.** `AppServices.UpdateDistribution.UpdatesEnabled=false`;
   `CheckUpdatesOnStartupAsync` returns early; comments say repository private /
   anonymous GitHub Releases unusable; `ReleasesPageUrl`. `AutoCheckEnabled`
   can't make disabled `UpdateDistribution` true. No claim installer / auto
   updater works. `GitHubReleaseSource`, `UpdateDownloader`, `UpdateWindow`
   implementation doesn't prove public distribution. Portable packaging separate.
5. **Rendered `HeroVersions`.** `MainWindow.ShowHero` renders when Home trending;
   source comments + `ToDo` say functionality not implemented; no `Click`, no
   version source; `VersionCount`, `Versions`, `VodTitle`, `HomeHero`,
   `HomeVodTile` version fields not verified. Status **Planned / not implemented**,
   not “working”. No claim `HeroVersions` hidden in all configurations.
6. **Project docs stale / contradictions.** `dev-readme` old version output
   `OwnTV-0.3.1`, portable output vs script `OwnTV-$Version`, current `0.3.3`;
   `dev-readme` F phases called done doesn't prove exhaustive; comments called
   “M0 spike” on `MpvPlayer` don't override verified current capabilities.
   Some source XML comments contradict actual called code, listed below.
7. **Pre-1.0 data policy.** Repository `AGENTS` says pre-1.0 backwards
   compatibility not required; schema / backups may change; tests for pre-1.0
   restoration not required. After 1.0 verified project policy requires real
   migration + backup compatibility tests. No claim current user data safe
   across builds. No actual pre-1.0 database restored.
8. **No secrets protection claim for local DB.** `Source.Username`,
   `Source.Password`, provider URLs, `EpgSettings`, `paired_devices`, `sync`
   secrets are persisted in local SQLite / settings when saving source; no
   app-level encryption-at-rest verified. No OS disk encryption claim. `.own`
   encryption doesn't change local DB. `DrmPolicy`, `M3uPlaylistParser` no DRM
   key retention. No actual secrets read / output. No claim logs are safe to
   share. `NetworkRedaction` only verified helper. `XtreamAccount` comment
   claiming credentials never persisted conflicts with verified `CatalogWriter`
   + SQLite. `ProxyConfig` comments warn generated proxy URI with credentials
   must not be logged.
9. **Credential + sensitive backup scope.** Xtream `F2BackupFacts`, Stalker
   source / EPG settings, `paired_devices`, `.own`, local sync can include
   verified sensitive fields; no claim all secrets excluded from backups / sync.
   No actual keys / credentials / private URLs shown. `DrmScheme` only for DRM.
   No claim `.own` encryption is mandatory. `ExportBackupAsync` password optional
   where verified; `OwnBackupPayloadCodec` encrypted formats separate.
10. **Source disposal gap.** `AppServices.DisposeAsync` verified disposal list
    doesn't dispose current `_f2Client`; previous `_f2Client` disposed on
    `RebuildNetworkClients`; no change made. No claim complete disposal audit.
    Other verified unlisted fields in Windows Architecture. No memory leak
    claim, only source-level finding.
11. **Source update doc conflict.** `AppServices.UpdateSourceDetailsAsync` XML
    doc says blank name/address keeps current; called `UpdatePlaylistSourceAsync`
    requires nonblank `name`, converts blank `url` to null. `SqliteSourceRepository.UpdateSourceAsync`
    throws for blank name, writes null URL. No claim doc is runtime behavior.
12. **Xtream type comment conflict.** `XtreamClient` says read-only + no
    credentials persisted / logged; actual Xtream panel reads + `CatalogWriter`
    persists source username / password + provider URLs. No claim comment
    overrides actual persistence. No actual secret output.
13. **Xtream `GiveUpMs`.** `Source.GiveUpMs`, `XtreamImportRequest.GiveUpMs`,
    `CatalogSourceDescriptor`, `SqliteSourceRepository`, `Migrations`, UI
    `SaveCatchupSourceAsync`, `F2BackupFacts`, app re-sync, `CatalogWriter`
    persistence + clamping (`0..600000`); **no verified runtime consumer** in
    inspected source. Persistence doesn't prove give-up behavior. No claim
    MPV timeout uses it. Related UI `Settings.Live.CatchupSources.GiveUp`.
14. **Catch-up conditions.** `Channel.Catchup`, `Channel.CatchupDays`,
    `Channel.CatchupSource`, `Channel.CatchupType`, `Channel.CatchupCorrectionMin`,
    `Programme.CatchupUrl`, `Source.CatchupDays`, `Source.CatchupPreferHls`,
    `Source.ServerTimeZone`, `Source.Kind`, `Source` provider fields; no claim
    all provider importers populate. `CatchupResolver` checks `Channel.Catchup`
    + title; generated output can be null. `PlayerView.UpdateCatchupAvailabilityAsync`
    enables controls when `Channel.Catchup || Source.CatchupDays>0 || Xtream`;
    `PlayCatchupAsync` checks actual `CatchupResolver`. `GuideView` checks
    `Programme.CatchupUrl`. No claim source `CatchupDays` proves provider
    archive. No claim `CatchupPreferHls`, `CatchupCorrectionMin`, `CatchupType`,
    `CatchupSource`, `CatchupDays`, `CatchupPreferHls`, `ServerTimeZone` are
    universally honored. **`CatchupPreferHls` isn't passed to `CatchupUrl.ForM3u`;
    `CatchupPreferHls` is passed to Xtream.**
15. **Catch-up routing differences.** In-player `PlayCatchupAsync` uses
    `CatchupResolver`; `GuideView.OnWatchCatchup` uses `Programme.CatchupUrl`;
    `MainWindow.OnGuideCatchup` uses `PlayerView.PlayAsync`, no source UA /
    Referer in shown handler. `Programme.CatchupUrl` generated / stored per
    provider; XMLTV no catch-up in shown `XmltvEpgSource`. `PlaybackRequest`
    can carry UA / Referer only when `ResolvedPlayback` has them.
16. **External player ordering + headers.** `PlayerView.ShouldUseExternalPlayer`
    checks executable + optional extension; `LaunchExternalPlayer` `Process.Start`
    with URL only; no UA / Referer / proxy / DRM key; no progress forwarding
    shown. Optional `external_player_path`, `external_player_formats`. Blank
    formats allows all when executable exists. No claim external app shares
    `MpvPlayer` reconnect / progress / DRM refusal. **Verified source ordering
    discrepancy:** `StartPlaybackCoreAsync` checks external player before
    `MpvPlayer.OpenAsync`, and `ShouldUseExternalPlayer` doesn't check
    `DrmScheme`; source inspection doesn't prove `DrmPolicy` refusal runs first.
    No application change made. In-app `MpvPlayer` returns
    `DrmPolicy.UnsupportedErrorCode` + no `LoadCurrent` when
    `DrmPolicy.Parse(request.DrmScheme)` returns non-`None`, not for every raw
    non-`None` scheme string.
17. **DRM scope.** `DrmScheme` `None`, `Widevine`, `ClearKey`, `PlayReady`,
    `FairPlay`, `Unknown`. `DrmPolicy.IsUnsupported` returns true for any enum
    scheme other than `None`; actual `MpvPlayer` / `RecordingEngine` first apply
    `DrmPolicy.Parse`. Recognized non-`None` scheme names are refused; verified
    `DrmPolicy.Name(Unknown)="DRM"` + `DrmPolicy.Parse("DRM")=None` mismatch
    for generated unrecognized Kodi `license_type` remains a scheme-handling
    discrepancy. No key material / licence URL / key id retention;
    `DrmPolicy.FromKodiProperty` reads only `license_type`, not `license_key`;
    `M3uPlaylistParser` `LicenseKeyProperty` doesn't retain key. No DRM key
    recovery / verified DRM playback. **Ordering nuance for external player
    above.** No claim upstream Mobile / Core cannot DRM; Windows lacks verified
    DRM-enabled playback.
18. **Playback features not verified.** No PiP, Multiview, SoundOnly,
    `DockedMiniPlayer`, `MiniPlayer`, `SleepTimer`, `Cast`, `ExoPlayer`,
    `MediaFoundation`, `WinRT`, `FFmpeg` second engine, rendered test. Single
    `MpvPlayer`; `MpvPlaybackError`; `MpvStartLadder` local retry only. No
    network retry in `MpvStartLadder`. `LiveReconnectPolicy` separate bounded
    reconnect, not provider `MaxConnections`. No claim `GiveUpMs`. No claim
    stream-level headers for all providers. No claim codec / HDR / rendering
    output tested. No claim full player preference rendering.
19. **Source testing.** `SourceConnectionTester.TestAsync` supports `m3u` +
    `stalker`; Xtream returns `SourceTestResult.Unsupported`. Xtream-specific
    `Xtream.IsXtreamAccountAsync`, `AccountStatusAsync`, `AuthOk` not same as
    generic Xtream test. `SourceConnectionTester.TestM3uAsync`, `TestStalkerAsync`.
    `MeasureAsync`, `CandidateUrlsAsync`, `ConnectionProbeRun`, `MaxStreams=4`,
    `ProbeBudget`, `MaxCandidates`; no claim real provider ceiling. No claim
    `SourceTestResult.Ok` means streams play.
20. **Catalog sync partiality.** No claim every provider has complete replace /
    prune / preserve / rollback / `removeMissing`. `SyncScopeChoice.Off`,
    `Later`, `Now`. `SyncLive`, `SyncMovies`, `SyncSeries`. `removeMissing`,
    `Prune*`. **M3U explicit `live` verified scope:** explicit `live`
    `type` / `tvg-type` blocks untagged progressive classification but doesn't
    override contradictory VOD / series tags; source comment says `always wins`
    without those conditions. No claim `CatchupType` explicit `live`, etc.
    Source `CatalogWriter`, provider-specific error handling in pages.
21. **No recurring provider scheduler.** `App.OnStartup` one-shot
    `RefreshDuePlaylistsAsync`, `RefreshDueEpgSourcesAsync`, `QueueTrendingRefresh`;
    manual `ResyncSourceAsync`, `RefreshEpg*`. No verified `DispatcherTimer`,
    `BackgroundService`, `IHostedService`, `WorkManager`, Windows scheduled
    task, recurring auto refresh. `PlaylistRefresh`, `PlaylistRefreshMode`,
    `Hours6`, `Hours12`, `Manual`, `Startup`, `Off`, `ManualDays`. Startup
    `Manual` `Threshold`, `ManualDays`, not recurring. No claim app checks due
    sources periodically after startup. Local `SyncCoordinator` recurring
    sync only if `AutoSyncEnabled`, not provider refresh.
22. **No auto match.** No verified Windows `EpgMatcher`, `EpgAutoMatcher`,
    `EpgMatchResolver`, matching UI, review list, `Match`, `Auto-match`,
    `Match EPG`, `MatchName`, name-based matching. `Channel.EpgChannelId`,
    `ChannelMap`, Xtream `EpgChannelId`, M3U `tvg-id`, Stalker `xmltv_id`,
    `native_id`, `ChannelKey` require matching key. No claim provider can find
    matching guide automatically. Upstream Core verified separately.
23. **Reduced XMLTV.** `XmltvEpgSource`, `XmlReader`, `DtdProcessing.Ignore`,
    `XmlResolver=null`. Reads only `programme`, `title`, `desc`, `start`, `stop`,
    `channel`. Requires valid interval + nonblank title + channel; `stop<=start`
    invalid; invalid stamps invalid. No `<channel>`, `<icon>`, `<category>`,
    `<episode-num>`, `<sub-title>`, `<language>`, `<rating>`, `<x-*>`;
    no `CatchupUrl`, `Catchup`, `CatchupSource`, `CatchupType`, `CatchupDays`.
    No claim XMLTV schedule / archive fields. `FeedDedupe`, `EpgPriority`.
24. **EPG coverage + retention.** `SqliteEpgStore.RetentionMs=7 days`; `ApplyAsync`
    removes ended `epg_programmes` `end_ms < now-retention`. No claim historical
    archive retention / complete schedule. Xtream `ShortEpg` `limit=50`, `Schedule`
    `ArchiveGuidePlan`, `ArchiveGuidePlan.WindowStart`, `MaxBack`, `RefetchMs`,
    `RetryMs`, `DefaultCatchupDays`, `WindowStart`, `ToStore`; no claim
    full Xtream schedule download. Xtream `Source.CatchupDays`, `Source.ServerTimeZone`.
    `GuideView` day range `-7..14`, no claim arbitrary history. No claim
    `SlotMinutes` applied. `SqliteProgrammeQuery.StreamAsync` raw +
    `ListAsync` `EpgPriority`. No claim profile-specific EPG; verified
    `KidsChannelQuery` nuance. `PlayerView.LoadEpgAsync`. No claim `Description`
    in PlayerView, `GuideView` has it. `SqliteEpgSettings`. No claim XMLTV
    channel `<channel>` matching. No claim `Programme` `Stop` alias; field is `EndUtc`.
25. **Kids + PIN + profile.** `Profile`, `ProfileManager`, `PinGate`, `PinDoor`,
    `ProfilePin`, `PinResult`, `MaxFailures`, `LockoutMs`, `Profile.IsKids`,
    `Profile.PinHash`, `VodLibrary.KidsOnly`, `KidsOnly`, `VodCategory`,
    `VodLockedCategories`, `CategoryVisibility`, `VodCategoryVisibility`,
    `AdultCategoryClassifier`, `SettingsLocked`, `VerifySettingsPinAsync`. No
    claim PIN recovery / PIN reblock test claimed; source `PinGate` inspected.
    No claim source content per-profile; provider catalog shared + per-profile
    state. `vod_locked_categories` key `category_name`, not per-profile in
    schema. No claim `vod_locked_categories` per profile. No claim `SyncFacts`
    per profile unless keys verified. No rendered PIN test. No claim
    `KidsChannelQuery.ListEpgKeysAsync` filters kids; verified
    `ListGuideChannelsAsync` does. No claim `ListEpgKeysAsync(sourceId)`
    applies kids + regex separately if query called directly; `GuideView`
    filtered path.
26. **State + UI.** No claim complete event / dispatcher / cancellation /
    disposal / keyboard / mouse / accessibility / localization / theme / XAML
    inventory. No claim rendered visual parity. `HeroVersions`. No claim
    `DownloadsView` `ShellView`. `Downloads` via `OnNavigateDownloads` +
    `MoviesView`. No `SeriesView`. `MoviesView` reused. `SyncProtocol`. No claim
    `LocalSyncView` state removed on app exit; app disposal verified. No claim
    all transient state persists. No claim view-local preferences saved unless
    explicitly. No claim `GuideView` per-profile `Guide` category in Core
    applies. `Dispatcher`. `async void`. `FireAndForget`. No `Page`.
27. **Localization.** No claim complete key / placeholder / formatting /
    translation-quality / right-to-left / rendered language checks. No claim
    26-language parity. `TranslationSource`, `AppLanguages`, `ResourceManager`,
    `.resx`. Fallback current culture → Portuguese → key, with `ResourceManager`
    neutral possible according actual `ResourceManager`; `TranslationSource`
    doesn't explicitly query English first. Source `THIRD_PARTY_NOTICES` F6
    EN-US matching + Core attribution doesn't prove actual translation content.
    Hard-coded strings remain. No claim provider content / provider names /
    logs are localized. `AudioTrack`, `SubtitleTrack`, `Media` != UI language.
28. **Local sync + backup.** No claim full Core + Mobile peer test. Protocol
    version + section + `SyncScope`, `SyncPreferences`, `SyncProtocolMode`,
    `CorePayloadVersion`, `Version`, `F2BackupFacts`, `CoreBackupJson`,
    `BackupSection`, `SchemaVersion`, `MergePolicy`, `EntityVersion`. No claim
    all source provider data syncs. No claim conflict winners beyond
    `MergeEngine` verified test reading. No claim `.own` full interoperability /
    encryption / assets / profile / schema compatibility. No claim backup
    contains no secrets. `AssetFileStore`. No claim source removal removes
    per-profile facts in all cases. No claim backup export is atomic across
    provider data + sync payload. No claim sync server safe on untrusted
    network. `SyncServer` `SocketException`, port conflicts, `AutoSyncServer`.
    No claim app auto starts sync if port conflict. `StartSyncAsync` returns
    early. No claim `GapMs` minimum applies to `EpgRefresh`; `SyncCoordinator`
    verified `_gapMs`. No claim pre-1.0 `.own` compatibility. No actual
    backup content read.
29. **Recordings + downloads + Sports + trending.** No claim complete recording,
    download, reminder, scheduling, restart recovery, provider-refusal / retry
    details beyond verified; `RecordingManager`, `RecordingEngine`,
    `recording_schedules`, `local_recordings`, `reminder_fired`. No claim
    `VodDownloadService` `Paused` `Failed` auto resumes. `InitializeAsync`
    verified only `Queued` + `Downloading` requeue + reset; no tested restart.
    `MaxTransferAttempts=3` only provider refusal `429` / `458`;
    `DownloadPolicy.BackoffSeconds`, `Retry-After`, `DownloadErrors.Retry`;
    verified `MaxTransferAttempts` exhausted provider-refusal returns `Paused`,
    not `Failed`. No claim free-space / export / `create_link` refresh /
    offline. `Sports`, `SportsNotifier`, `SportsService`, `EspnSportsSource`;
    no rendered + real test; disabled feature doesn't claim cache deletion
    unless verified. `Trending`, `Home`, `VodMetadata`, `Tmdb`. No claim
    `HeroVersions`. No claim full Sports + Trending parity. `Recording` DRM
    refusal verified `RecordingEngine`, no DRM. No claim external process
    recording. No claim `Reminder` firing real test. No claim `VodDownload`
    speed / range / multi-connection real provider test.
30. **HTTP + network + cache.** No claim universal timeout / retry / proxy /
    DNS / cache policy. `NetworkClientFactory`, `BoundedDns`, `SocketsHttpHandler`,
    `ProxyConfig`, `DnsConfig`. SOCKS isn't supported. HTTP proxy only app-wide.
    No per-source proxy. `ProxyConfig.ToUri`, `ToMpvProxy`, proxy auth +
    credentials not output. No claim `NetworkRedaction` wraps all logs. No
    claim cache encryption / eviction / TTL / disk size. EPG `7d`, logo `1h`
    failure TTL + `2_000_000`, `ChannelLogoCache`, `VodArtwork`, `AssetFileStore`;
    rest partial. No claim real network. No claim `HttpClient` response cache.
    No claim `GiveUpMs`. No claim global `HttpClient.Timeout`; component
    timeouts differ `StalkerPortalClient=30s`, `StalkerVodSource=45s`,
    `SourceConnectionTester=15s`, `ChannelLogoCache=6s`, `VodDownloadService`
    `TimeoutInfiniteTimeSpan`. `NetworkClientFactory` sets none. No claim
    provider-network cancellation restores external side effects.
31. **Build + package + native.** SDK `10.0.400`, `rollForward=latestFeature`,
    Windows + WPF + WinExe; no claim build on non-Windows. `mpv-2.dll`, pinned
    native build + SHA256, `native/mpv/README`, `scripts/publish-portable`;
    `publish-portable` `win-x64`, self-contained, `PublishSingleFile=false`,
    `portable.txt`, `data`, `native/mpv/THIRD_PARTY_NOTICES`, `mpv` checks. No
    claim mpv binary committed. No claim package tested. Build actually run;
    no real DLL hash check for this doc task except source reading; `git
    check-ignore` verified DLL untracked local. No claim current local DLL
    content hash checked. No claim pinned `mpv` rendered. No claim CLI all
    switches tested; source listed `--protocol-probe`, `--seed-synthetic`,
    `--stats`, `--reimport-stalker`, `--query-bench`, unknown returns `2`.
32. **Documentation scope.** Wiki docs inspected source + relevant tests +
    upstream Core + Mobile; not exhaustive generated XAML / bin / obj / package
    / logs / real user data. No claim all classes / methods read. No claim
    artifacts are source. No secrets. No claim unknown features implemented /
    unimplemented when insufficient. No claim source comments prove runtime.
    No claim rendered / provider test. No claim line numbers. No claim invented
    APIs / fields / protocols / versions / commits. No claim upstream Core
    other version. No claim actual Wiki published. No source modifications,
    no commit, no push. No ADR.

## Source contradictions vs implementation vs upstream

| Item | Source statement | Verified actual | Status / known difference |
|---|---|---|---|
| M3U explicit `live` | `M3uEntry.IsVod` comment “explicit `live` tag always wins”. | Explicit `live` `type` / `tvg-type` blocks untagged progressive; contradictory `series`, `vod`, `movie` tags still win; no literal `live`. | Source comment narrower than implementation; verified Core `core-1.0.72` + Windows conditions + Core `M3uVodByExtensionTest`; no app change. |
| Source update blank fields | `UpdateSourceDetailsAsync` XML says blank name/address keeps current. | `UpdatePlaylistSourceAsync` rejects blank name, nulls blank URL. | Verified contradiction. |
| `XtreamClient` credentials | `XtreamClient` comment says never persisted. | `CatalogWriter`, `Source`, SQLite persist Xtream username / password + URLs. | Verified contradiction; no secrets output. |
| `OwnTV.Desktop.App` composition | `AppServices` says views don't construct infrastructure. | `MainWindow.LoadProfileAsync` constructs `SqliteProfileRepository`. | Verified nuance. |
| `MpvPlayer` history | `MpvPlayer` summary called M0 spike. | Current verified `PlaybackCapabilities`, playback, reconnect, skip, etc. | Historical comment, not evidence to deny implemented source. |
| `Xtream` `Catchup*` | Core fields + Windows fields. | `XtreamCatalogImporter`, `StalkerCatalogImporter`, `M3u*` population differs. | Verified provider-specific difference. |
| `CatchupCorrectionMin` | Upstream `CatchupCorrection`, M3U `catchup-correction` / `catchup-correction-min`. | Windows `CatchupCorrectionMin`, M3U `catchup-correction` + `catchup-correction-min`. | Naming differs. |
| `SqliteEpgStore` source | `EpgFeed` negative synthetic IDs + `epg_source_id`. | `SqliteEpgStore`, `SqliteEpgFeedStore`, `SqliteProgrammeQuery`. | Verified source provenance; no invented numeric range. |
| `SourceConnectionTester` comment | One-shot reachability + subscription. | Xtream `Unsupported`, M3U + Stalker specifics. | Verified scope. |
| `README` portable version in `dev-readme` | `OwnTV-0.3.1`. | `Directory.Build.props Version=0.3.3`, script uses version `0.3.3`. | Verified stale docs. |
| VOD view names | Various docs `Vod*`. | Actual `Vod*`, `MoviesView`, `PlayerView`. | No invented `SeriesView`. |

## Feature-specific known limitations

- **Xtream:** [Xtream Integration](Xtream-Integration.md); `CatchupDays`,
  `CatchupPreferHls`, `CatchupCorrectionMin`, `CatchupType`, `CatchupSource`,
  `CatchupDays`, `CatchupPreferHls`, `CatchupPreferHls`, `Referer`, `UserAgent`,
  `PreferHls`, `ServerTimeZone`, `GiveUpMs`, `DirectSource`, `DrmScheme`,
  `XtreamUrl.Xmltv`, `XtreamSchedule`, `Auth`, `MaxConnections`. No DRM.
- **M3U:** [M3U Integration](M3U-Integration.md); explicit `live`, `Catchup*`,
  `EXTVLCOPT`, `KODIPROP`, `StreamHeaders`, `ManifestType`, `DRM`, `XMLTV`,
  `AutoMatch`, `Content`, `File`, `Series`, `Vod`, `CatchupCorrectionMin`,
  `CatchupType`, `CatchupSource`, `CatchupDays`, `CatchupPreferHls`. No content
  license inference. No arbitrary Core rescue. No key retention.
- **Stalker:** [Stalker Integration](Stalker-Integration.md); real portal
  variants, `Catchup*`, `is_series`, `get_profile`, `XMLTV`, `Match`, `ChannelMap`,
  `StreamTemplate`, `Signature`, `DeviceId`, `DeviceId2`, `SerialNumber`, `Login`,
  `Password`, `MAC`, `UserAgent`, `Referer`, `Cmd`, `CreateLink`. No claim
  `XtreamCatalogRollback` used for Stalker. No created source cleanup shown.
- **EPG + playback:** [Playback and EPG](Playback-and-EPG.md); no full XMLTV,
  matching, profile, schedule, retention, rendered. No invented.
- **Catalog + sync:** [Catalog and Synchronization](Catalog-and-Synchronization.md);
  [Application Data Flow](Application-Data-Flow.md); no complete sync + backup
  + scheduling + restart + provider test.
- **Windows:** [Windows Architecture](Windows-Architecture.md);
  [WPF Components](WPF-Components.md); [State Management](State-Management.md);
  [Background Tasks](Background-Tasks.md); no exhaustive. `_f2Client`
  disposal + `HeroVersions` + source update + `Mpv*`. No rendered.
- **Upstream:** [Upstream References](Upstream-References.md); no claim
  OwnTV_Core + OwnTV_Mobile maintained; no claim version mismatch resolved;
  no `Unknown` upgrade to `Verified`. No external upstream build test. No
  Core `core-1.0.72` substitution. No actual Mobile pinned SHA in OwnTV.Windows
  found. No invented release notes / SHA / URL / version. No GPL ownership
  transfer. No Wiki publish.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`, version `0.3.3`, commit
  `218de57d3ce244249932bf09d3dd0048e02dea30`, verification Verified for named
  findings; Partially verified for full testing + upstream + runtime.
- `README`, `THIRD_PARTY_NOTICES`, `ToDo`, `dev-readme`, `AGENTS`, `Directory.Build.props`,
  `global.json`, `OwnTV.Windows.sln`, `Migrations`, `App`, `AppServices`, `MainWindow`,
  `PlayerView`, `MoviesView`, `SettingsView`, `GuideView`, `SourceConnectionTester`,
  `MpvPlayer`, `MpvStartLadder`, `LiveReconnectPolicy`, `DrmPolicy`, `Catchup*`,
  `Xtream*`, `M3u*`, `Stalker*`, `Sqlite*`, `Sync*`, `Backup*`, `Vod*`, `native/mpv`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, exact tag verified; relevant source + tests + release + license inspected.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, actual checkout verified; `README`, `CHANGELOG`, `AddSource`, `Player`, `Guide`, `Sync`, `License`; no real-device.
- Build / test output from actual run in this task; no external logs or secrets.

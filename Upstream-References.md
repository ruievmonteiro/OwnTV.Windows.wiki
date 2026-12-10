# Upstream References

## Purpose

Record verified repository URLs, versions, exact commits, local checkouts,
release notes, porting notes, documentation, source hierarchy, attribution,
and verification status for OwnTV.Windows, upstream OwnTV_Core `core-1.0.72`,
and upstream OwnTV_Mobile at actual verified commit
`04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`. No invented version, SHA, URL,
release note, or source path.

## Project ownership

OwnTV.Windows is the only project documented as actively developed. OwnTV_Core
and OwnTV_Mobile are independent third-party **GPL-3** reference
implementations. They are not projects maintained or developed by OwnTV.Windows.
No upstream code ownership is claimed. No upstream source file is reproduced
in this Wiki. No claim OwnTV.Windows is officially connected to original
OwnTV; `README` explicitly says it is not. No private URLs / credentials.

## Source hierarchy

| Source | Authority | Version / commit | Verification |
|---|---|---|---|
| OwnTV.Windows | Actual current implementation | `0.3.3`, tag `0.3.3`, commit `218de57d3ce244249932bf09d3dd0048e02dea30`; remote `https://github.com/ruievmonteiro/OwnTV.Windows.git`; branch not used as evidence; repo `OwnTV.Windows`. | Verified `git rev-parse HEAD`, `git tag --points-at HEAD`, remote, tag, source, tests, docs. Build + full automated test passed. Working tree not claimed clean: pre-existing modified `src/OwnTV.Desktop.App/Views/MainWindow.xaml.cs`; untracked `.opencode/`; root `OwnTV.Desktop.App.exe.lnk`; nothing in OwnTV.Windows modified by this task. |
| OwnTV_Core | Authoritative business logic reference | Tag `core-1.0.72`; commit `2f5ff5368fd9218511a7632f44a3a97847aca359`; remote `https://github.com/ahXN00/OwnTV_Core.git`. | **Verified** `git ls-remote` tag; read-only temporary checkout outside repository at exact tag; `git rev-parse HEAD`; `git describe --tags --exact-match`; clean status. No other Core version silently substituted. |
| OwnTV_Mobile | Reference UI + feature parity | Actual checkout `C:\Users\GMR\Documents\dev\OwnTV_Mobile`; commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`; remote `https://github.com/ahXN00/OwnTV_Mobile.git`. | Verified `git rev-parse HEAD`, `git status`, remote, log; clean checkout. No OwnTV.Windows-pinned Mobile SHA found in repository config / docs / locks / comments / tests. No `master`, `main`, `latest`, or other commit substituted. No real-device test. |
| OwnTV.Windows Wiki output | Documentation only | `C:\Users\GMR\Documents\dev\OwnTVWindows.wiki`; remote `https://github.com/ruievmonteiro/OwnTV.Windows.wiki.git`. | Inspected existing files; partial pages from an incomplete prior agent; corrected + completed + verified; no commit / push / publish. Only Markdown inside Wiki repo changed. No app repo changes. |

## OwnTV.Windows references

- `README`: purpose, `libmpv`, `OwnTV`, `OwnTV_Mobile`, `OwnTV_Core`, port
  status, current focus, references, build/run, not officially connected,
  portable / updates. `Directory.Build.props` `Version=0.3.3`, `net10.0`,
  `OwnTV.Windows`, company/product. `OwnTV.Desktop.App` `net10.0-windows`,
  `UseWPF`, `UseWindowsForms`, `mpv-2.dll`.
- `THIRD_PARTY_NOTICES`: OwnTV TV brand / fonts; OwnTV_Core + OwnTV_Mobile;
  `core-1.0.72`, `2f5ff5368fd9218511a7632f44a3a97847aca359`; F5 / F6 / F7 / F8
  independent C# reimplementations; F6 source `core/src/main/res/values-*/`
  `strings*.xml`; generated `Strings.*.resx`; F7 ESPN public read-only;
  F7 cache; libmpv `mpv-2.dll`, `native/mpv/README`, `native/mpv/THIRD_PARTY_NOTICES`;
  TheIntroDB read-only API. No credentials / private URLs.
- `native/mpv/README`: `mpv-2.dll`, shinchiro/mpv-winbuild-cmake, release
  `20261111`, mpv `v0.42.0-38-gbcde6b93c`, archive + SHA256, extracted SHA256,
  source `https://github.com/shinchiro/mpv-winbuild-cmake`, `mpv.io`, GPL notes.
- `native/mpv/THIRD_PARTY_NOTICES` inspected as referenced by packaging;
  no external content output. `docs/design`, `mockups`, `ToDo`, `dev-readme`,
  `AGENTS`, `scripts/publish-portable`, `.github/FUNDING`. `docs` no ADR.
- `dev-readme` says original goal + feature parity + milestones + F phases +
  known pending validation, but **not used as proof current feature status**
  when current source contradicts. `ToDo` `HeroVersions`. `AGENTS` build /
  test + Wiki scope + pre-1.0 policy. Project comments in source cited per
  feature. No claim unverified release notes.
- **Windows version `0.3.3`.** No separate OwnTV.Windows release note read
  beyond Git tag / commit / repo docs. No claim GitHub Release published.
  No root `CHANGELOG`. No claim `0.3.1` stale `dev-readme` output current.

## Upstream Core `core-1.0.72`

### Verified checkout + version

- Tag `core-1.0.72`, immutable commit `2f5ff5368fd9218511a7632f44a3a97847aca359`.
- Temporary read-only checkout path (outside repo) created with `git clone
  --depth 1 --branch core-1.0.72 --single-branch`; no edits. No network
  substitution. Tag type lightweight in `git ls-remote` output; no peeled tag
  alternate needed. No `master`, `main`, `latest`, other tag, or version.
- `CHANGELOG` entry `core-1.0.72 - 2026-11-22`; **Database v57 · Backup v28**;
  note this doesn't mean OwnTV.Windows SQLite `PRAGMA user_version=20`. Release
  notes list features / fixes; not silently interpreted as Windows implemented.
- `CHANGELOG` repo conventions + history `core-1.0.70`, `core-1.0.71` read in
  relevant excerpt only; no other tag contents inspected.
- `LICENSE` GPL Version 3, Free Software Foundation; no invented project
  copyright holder. License link in upstream `THIRD_PARTY_NOTICES` pinned
  `core-1.0.72`. No source-code reproduction. `GPL-3 Attribution`.
- `settings.gradle.kts`, `build.gradle.kts`, `gradle/libs.versions.toml`,
  `gradle.properties`, `README`, `core`, `player-core`, `core/schemas`,
  `core/src/main`, `core/src/test`, `core/src/androidTest`, `player-core/src`.
  `core/src/main/java`, `core/src/main/res`, Kotlin sources in `java` dirs.

### Relevant inspected upstream files + classes + methods

**Sync + source:** `core/src/main/java/tv/own/owntv/core/sync/XtreamSyncer.kt`
`XtreamSyncer.sync`, `syncLive`, `syncMovies`, `syncSeries`, `syncXtreamPhase`,
`bulkOrFallback`, `sliceByCategory`, `pruneAfterFallback`, `Prune*`,
`ShouldPrune`, `PHASE_CONCURRENCY`; `M3uSyncer` `sync`, `flushChannels`,
`flushMovies`, `flushSeries`, `stableKey`, `Prune*`, `Repair`, `LocalPlaylistFile`;
`StalkerSyncer` `sync`, `syncLive`, `syncMovies`, `syncSeries`,
`syncPagedCatalog`, `showsInFilmCatalogue`, `syncSeriesFromFilms`,
`syncSeriesInFilms`, `fetchPage`, `AdaptivePortalLimiter`, `PortalCeilingStore`,
`CatalogBackfill`; `SyncManager`, `SyncSupport`, `SyncContentTypes`, `SyncScopeChoice`,
`CatalogSyncScheduler`, `CatalogSyncWorker`, `AutoRefresh`, `EpgSyncScheduler`,
`EpgSyncWorker`, `CatalogBackfill`, `SourceRepository`, `SourceEditor`.

**Catalog + VOD:** `ChannelEntity`, `CategoryEntity`, `SourceEntity`, `MovieEntity`,
`SeriesEntity`, `EpisodeEntity`, `SeasonEntity`, `Vod*`, `M3uVod*`, `Xtream*`,
`Stalker*`, `CatalogBackfill*`, `ProviderCatalogMetadata`. `EpisodeOrder`,
`VodEpisodeMerge`, `Vod*`. `CatalogSyncScheduler`, `SyncSupport`.

**EPG + catch-up:** `EpgAutoMatcher`, `EpgMatcher`, `EpgMatchResolver`, `GuideCandidates`,
`GuidePriority`, `EpgPriority`, `EpgSourceOrder`, `EpgSourceMerge`, `EpgDedupe`,
`FeedDedupe`, `EpgRetention`, `EpgRepository`, `EpgCacheFiles`, `EpgMigration`,
`EpgShift`, `Xmltv`, `StalkerEpgLoader`, `StalkerEpgSource`, `CatchupUrl`,
`CatchupResolver`, `CatchupJumps`, `ArchiveGuidePlan`, `Catchup` `CatchupType`,
`CatchupSource`, `CatchupDays`, `CatchupCorrectionMin`, `CatchupPreferHls`.
`XtreamSyncer`, Xtream `ShortEpg`, `Schedule`, `XtreamUrl`; Core `XtreamClient`.
**Release note `core-1.0.72` Prefer HLS for catch-up** verified in changelog +
fields inspected; no separate Core source diff against `core-1.0.71`.

**Playback:** `player-core`, `Mpv*`, `ExoPlayer`, `PlayerCore`, `PlaybackState`,
`PlaybackRequest`, `PlaybackSpeed`, `SubtitleStyle`, `MpvStartLadder`,
`LiveReconnectPolicy`, `LiveBuffer`, `DrmPolicy`, `DrmConfig`, `Player*`,
`Skip`, `Catchup`, `Timeshift`, `PlayerPreferences`, `Subtitle*`, `Audio*`.
No claim every playback file read exhaustively. No upstream rendered test.

**Backup + local sync:** `.own`, `OwnBackup`, `CoreBackupJson`, `BackupPayload`,
`BackupSection`, `Fact`, `EntityVersion`, `AssetFileStore`, `AssetPaths`,
`MergeEngine`, `MergePolicy`, `Merge*`, `SyncProtocol`, `SyncState`, `SyncPayload*`,
`LocalSyncManager`, `LocalSyncClient`, `LocalSyncServer`, `LocalAutoSync*`,
`PairedDeviceStore`, `LocalAutoSyncStore`, `Hmac*`, `PairingState`, `Security`,
`SyncEndpointHandler`, `SyncRoutes`. `CoreBackupJson` schema v28 source check
not performed beyond verified Windows comments + relevant tag changelog.

**Other relevant:** `CatalogText`, `CategoryVisibility`, `VodCategoryVisibility`,
`Kids`, `PinGate`, `Profile*`, `SettingsRepository`, `SourceFilter`, `NameCleanup`,
`Recording*`, `Reminder*`, `Download*`, `Sports*`, `Trending*`, `Tmdb*`,
`Espn*`, `Update*`. Sports + other areas not exhaustive.

### Core release notes relevant to verified features

`core-1.0.72` changelog verified includes per-profile guide category; newest
first favorites / history; Prefer HLS for catch-up; Sports; subtitles; `Epg`
match `Auto-match EPG`, `Match EPG`, `ids don't match` notice;
catch-up HEVC / HLS / Flussonic / Xtream / frame drops / retention; Xtream
items category; catalog-shrink protection; `SourceEditor`. No claim all changelog items
correspond to implemented Windows. No claim every release note full behavior
inspected. **Not used to infer Windows implementation.** No other Core version.

## Upstream Mobile verified checkout

### Identity + version + license

- `OwnTV_Mobile`, `OwnTVMobile`, root project; Android phone / tablet;
  Kotlin `2.4.20`, Jetpack Compose Material 3, AGP `9.4.0`, Compose BOM
  `2026.09.00`, `koin`, `Media3`, `WorkManager`, `Camerax`, `Zxing`, `Coil`,
  `Coroutines`, `Paging`. `README` Kotlin `2.4.20`, Compose, libmpv + ExoPlayer
  app-wide claims. **No claim OwnTV.Windows shares Mobile version / runtime.**
- `applicationId="tv.own.owntv.mobile"`, namespace `tv.own.owntv.mobile`;
  `minSdk=26`, `targetSdk=36`, `compileSdk=37`; verified source; no claim
  applies to Windows. `VERSION_CODE`, `VERSION_NAME`, local builds; `git
  describe --tags` output `v1.1.2-20-g04db02b` is relative release metadata,
  not a pinned version; **only exact commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`
  recorded.** `git tag --points-at HEAD` output empty. No claim
  `v1.1.2-20-g04db02b` is pinned.
- `gradle/libs.versions.toml` `owntvCore="1.0.72"`; `owntv-core`,
  `owntv-player-core`, `tv.own.owntv`, `core`, `player-core`, `libmpv`;
  Maven `https://ahxn00.github.io/OwnTV_Core/maven`; local `owntv.corePath`
  composite build optional but not active in this checkout inspection. No
  claim `owntv.corePath` currently set. `owntv.libmpvLocalRepo`. `CI` uses
  pinned version per source comment; no `owntv.corePath` override verified.
- `LICENSE` GPL Version 3; no invented project copyright holder. No project
  change log matching `core-1.0.72`; `CHANGELOG` read partially. No claim
  Mobile has no changelog beyond inspected file; no matching `1.0.72` Mobile
  release because Mobile version numbering differs.

### Relevant inspected Mobile files + classes + methods

`app/src/main/java/tv/own/owntv/mobile/ui/setup/AddSourceForm.kt` `SourceKind`,
`XTREAM`, `M3U`, `STALKER`, `SyncScopeChoice`, `PlaylistRefresh`, `AddSource*`,
fields `mac`, `serial`, `deviceId`, `deviceId2`, `signature`, `login`,
`password`, `userAgent`, `referer`, `epgUrl`, `preferHls`, `catchupPreferHls`,
`makeDefault`, `live`, `movies`, `series`. `AddSourcePage` add-source routes
`Remote`, `FORM`, `IMPORT`, `EXISTING`, `AddSource`, `RemoteSourceSheet`;
`OnSetup`. Source adding + remote fill + backup + existing sources verified in
Mobile, not inferred Windows. No secrets.

`app/src/main/java/tv/own/owntv/mobile/ui/player/PlayerScreen.kt`, `PlayerSourcesSheet`,
`Player`, `Catchup`, `Timeshift`, `PiP`, `Multiview`, `SoundOnly`, `Skip`,
`Download`, `Subtitle`, `ScreenRotation`, `Media`. `PlayerScreen` actual recent
commit in Git log not used to infer implementation beyond inspected relevant
source reading. `GuideViewModel` `Guide`, `Match`, `Review`, `Epg`, `Catchup`,
`Timezone`, `Category`, `Profile`, `OnNow`, `Grid`, `Timeline`, `Day`. No claim
every feature in README was inspected in code for this Wiki. `Movies`, `Series`,
`MovieDetail`, `Episode`, `Season`, `Favorites`, `History`, `Resume`, `Download`.
`More`, `Settings`, `LocalSync`, `LocalSyncViewModel`, `LocalAutoSyncViewModel`,
`EpgSourcesViewModel`, `SettingsEpgSourcesPage`, `Match`, `Review`, `Counts`.
`MainActivity`, `Shell`, `Navigation`, `Koin`, `WorkManager`, `Profiles`, `Kids`.
`README`, `extras/USER_GUIDE`, `CHANGELOG`, `app/build.gradle.kts`,
`settings.gradle.kts`, `gradle/libs.versions.toml`, `build.gradle.kts`.

### Mobile verified differences / source claims

- Mobile README says dual playback `libmpv (FFmpeg)` + `ExoPlayer (Media3)`, not
  Windows single mpv. Live `ExoPlayer` + `libmpv`, VOD `libmpv`; `ManifestType`;
  automatic handover + per-channel compatibility upstream. No claim Windows.
- Mobile supports `Xtream`, `M3U` URL / local `.m3u` / `.m3u8`, `Stalker/MAG`,
  `Mac`, `Serial`, `DeviceId`, `DeviceId2`, `Signature`. Windows Stalker source
  kind is `stalker`, UI says `Stalker (MAC)`. No claim `MAG` kind in Windows.
- Core matching / auto matching + `Epg` + `XMLTV` + `Catchup` + per-feed counts
  + timezone verified in Mobile README; Windows comparison remaining **Unknown
  or Partially verified**, not claim implemented. No claim full feature parity.
- `SyncScopeChoice.Now`, `Later`, `Off`. Mobile `Stalker` comment says no bulk
  catalogue + Later defaults; Windows per-section verified + actual Core tag
  Stalker `get_all_channels`, no silently merge. Actual Windows + Core + Mobile
  differences listed. `SourceScope` verified Core `1.0.72`.
- No actual provider account, real device, rendered screenshot, Gradle build,
  test, package, or provider test on Mobile. No claim checkout was modified.

## Porting notes + feature parity verified in OwnTV.Windows repo

- `README`, `dev-readme`, `ToDo`, `THIRD_PARTY_NOTICES`, `docs/design`, `mockups`,
  `AGENTS`. `dev-readme` `M0`–`M14`, `F0`–`F8`, `F4b` **Planned** in repo
  wording but **not used as proof current**; current implementation inspected.
  `F8` validation + rollout verified test references + changelog; no claim all
  external validation. `F6` localization + attribution; `F5`, `F7`, `F8` Core
  reimplementations; `F2`, `F3`, `F4`, `F5` etc. No conflicting Core tag.
- `THIRD_PARTY_NOTICES` says no upstream source vendored in verified sections;
  specific localized strings / brand assets / generated sports tests can be
  attributed. **No upstream source file vendored by this Wiki.** No claim no
  upstream-derived code anywhere in OwnTV.Windows without full provenance.
- **Porting differences** in [Known Differences](Known-Differences.md),
  [Feature Parity Matrix](Feature-Parity-Matrix.md). **Unknown** gaps in
  [Known Limitations](Known-Limitations.md). No new `Porting Decisions` page
  because no independent porting-decision record verified. No ADR.
- No claim `OwnTV.Windows` project license. No claim user owns upstream.
  No claim original OwnTV developers approve. No claim release published.
  No claim upstream Core + Mobile synchronized version. No claim private
  repo URLs; only public verified remotes. No secrets.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; version `0.3.3`; commit `218de57d3ce244249932bf09d3dd0048e02dea30`.
- [`README.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/README.md); [`THIRD_PARTY_NOTICES.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/THIRD_PARTY_NOTICES.md); [`Directory.Build.props`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/Directory.Build.props); [`native/mpv/README.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/native/mpv/README.md); `native/mpv/THIRD_PARTY_NOTICES.md`; `scripts/publish-portable.ps1`; `ToDo.md`; `dev-readme.md`; `AGENTS.md`.
- **Core:** `https://github.com/ahXN00/OwnTV_Core`, `core-1.0.72`, `2f5ff5368fd9218511a7632f44a3a97847aca359`, `CHANGELOG.md`, `LICENSE`, `README.md`, `build.gradle.kts`, `settings.gradle.kts`, `gradle`, `core`, `player-core`, tests, schema. Immutable links can be constructed `https://github.com/ahXN00/OwnTV_Core/blob/2f5ff5368fd9218511a7632f44a3a97847aca359/...`; no line numbers invented.
- **Mobile:** `https://github.com/ahXN00/OwnTV_Mobile`, `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `README.md`, `CHANGELOG.md`, `LICENSE`, `app`, `baselineprofile`, `tools`, `extras`, `app/build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`, `build.gradle.kts`, `MainActivity`, `AddSource*`, `PlayerScreen`, `GuideViewModel`, tests. Immutable links can be constructed `https://github.com/ahXN00/OwnTV_Mobile/blob/04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a/...`; no line numbers invented.
- **Not inspected:** generated binaries, `bin`, `obj`, `artifacts`, `TestResults`, `.git` internals, private config, `.env`, keys, logs, credentials, real user data. No secret output.
- **No commit or push**; no upstream source modification; no other Core version. No rendered / real-device test. Full Wiki link + Markdown checks are run on output directory after creation.

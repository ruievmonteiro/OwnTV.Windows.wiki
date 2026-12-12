# Feature Parity Matrix

## Purpose

Central verified comparison of **Upstream Core** `OwnTV_Core` `core-1.0.72`,
**Upstream Mobile** `OwnTV_Mobile`, **Windows** OwnTV.Windows at verified
commits. No unsupported claim of complete parity. Source details and evidence
are in linked pages.

## Source identification

- **OwnTV.Windows:** repository `ruievmonteiro/OwnTV.Windows`; version `0.3.3`;
  commit `218de57d3ce244249932bf09d3dd0048e02dea30`; current tag `0.3.3`;
  inspected `src`, `tests`, `native`, `docs`, `scripts`, `README`, `THIRD_PARTY_NOTICES`,
  `Directory.Build.props`, `OwnTV.Windows.sln`, `Migrations`, `AppServices`, providers.
- **Upstream Core:** `ahXN00/OwnTV_Core`, exclusive tag `core-1.0.72`, commit
  `2f5ff5368fd9218511a7632f44a3a97847aca359`; **Verified** exact tag checkout
  and remote tag commit. Relevant inspected `XtreamSyncer`, `M3uSyncer`,
  `StalkerSyncer`, `SyncManager`, `SyncSupport`, `CatalogSyncScheduler`,
  `AutoRefresh`, `EpgAutoMatcher`, `EpgMatcher`, `CatchupUrl`, `CatchupResolver`,
  `ArchiveGuidePlan`, `EpgPriority`, `SourceEditor`, `PlayerCore`, `Mpv*`, XMLTV,
  `CHANGELOG`, `LICENSE`. **Not silently substituted another version.**
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, actual verified checkout commit
  `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, clean status; remote `origin`;
  **not** `main`, `master`, `latest`, or another commit. No OwnTV.Windows-pinned
  Mobile SHA found. Mobile `gradle/libs.versions.toml` pins `owntvCore=1.0.72`.
  Relevant `AddSourceForm`, `AddSourcePage`, `PlayerScreen`, `PlayerSourcesSheet`,
  `GuideViewModel`, `EpgSourcesViewModel`, `LocalSyncViewModel`, `More`, `Movies`,
  `Series`, `README`, `CHANGELOG`, `LICENSE`. No real-device build / test run.
- **Evidence classes:** **Verified** source / test confirmed; **Partially
  verified** only parts confirmed; **Inferred** plausible not fully confirmed;
  **Unknown** insufficient; **Planned** future not implemented. No `Inferred`
  row below is promoted to Verified. No unsupported assumptions.

## Matrix

| Feature | Upstream Core `core-1.0.72` | Upstream Mobile @ `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | OwnTV.Windows @ `218de57d3ce244249932bf09d3dd0048e02dea30` | Verification status | Known differences | Remaining work |
|---|---|---|---|---|---|---|
| Source kinds + adding | Xtream, M3U local/remote, Stalker; `SourceEditor`; source options + scope. | `SourceKind.XTREAM`, `M3U`, `STALKER`; `AddSourceForm`, `AddSourcePage`; source add extras (remote, backup, existing sources verified in Mobile). | `m3u`, `xtream`, `stalker`; `SettingsView`, `AppServices`; per-source options + `SyncScopeChoice`. | Partially verified | Windows doesn't expose all Mobile / Core source add paths. Blank name/address XML doc conflict in `UpdateSourceDetailsAsync`. | Real source-add matrix; exact blank-value tests. See [Source Management](Source-Management). |
| Xtream | `XtreamSyncer`, `XtreamClient`, `SourceEntity`, `Catchup*`, `SyncContentTypes`, per-category fallback, stable upsert + prune; concurrent phases. | `SourceKind.XTREAM`, `AddSourceForm`, Core-backed Xtream sync. | `XtreamCatalogImporter`, `XtreamClient`, `XtreamUrl`, `Sqlite*`, `SyncRemainder`, `SyncScope`, `Catchup`. | Partially verified | No verified per-category fallback; simpler sync; `GiveUpMs` no verified runtime; `SourceConnectionTester.Xtream` unsupported; plain Xtream playback UA / Referer not always passed; no DRM. | Real panel, paging, truncation, timezone, archive, header, prune, rendered test. See [Xtream Integration](Xtream-Integration). |
| M3U | `M3uSyncer`, `M3uParser`, `M3uVod*`, stable synthesized keys, per-media prune, `Replace`, `Prune`, `Catchup*`, `StreamHeaders`, `DrmConfig`, `ManifestType`, scheduler. | `SourceKind.M3U`, local `.m3u` / `.m3u8`, remote, `AddSourceForm`, `CatchupPreferHls`. | `M3uPlaylistParser`, `M3uPlaylistImporter`, `M3uVodCollector`, `SqliteVodWriter`, `CatalogWriter`. | Partially verified | Native keys + classification + replacement / prune + scheduling + catch-up + per-channel headers + DRM + playlist tag coverage differ. **Explicit `live` comment narrower than actual `M3uEntry.IsVod` conditions**;
see discovered note. `CatchupPreferHls` not passed to `CatchupUrl.ForM3u`. `XtreamM3uLink` converts verified Xtream `get.php`. | Real playlist corpus; explicit `live`; headers / DRM scheme + key behavior; `CatchupType`. See [M3U Integration](M3U-Integration). |
| Stalker | `StalkerSyncer`, `StalkerClient`, `StalkerAuthManager`, `get_all_channels`, `get_ordered_list`, paged categories, concurrency, adaptive ceiling, `is_series`, `CatalogBackfill`, `Catchup*`. | `SourceKind.STALKER`, MAC + identity + optional login, `SyncScopeChoice`, Core. | `StalkerPortalClient`, `StalkerCatalogImporter`, `StalkerVodSource`, `StalkerVodImporter`, `StalkerEpg`, `SyncScope`. | Partially verified | No verified adaptive portal ceiling / `CatalogBackfill` / `is_series` auto split / `Catchup*` population; per-source playback credentials not all passed; `CreateLink` single-use; `SyncRemainder` details differ. | Real portal + truncated + page-failure + series-in-films + catch-up + auth test. See [Stalker Integration](Stalker-Integration). |
| Live TV | `ChannelEntity`, `Category`, `Source`, live query + EPG + catch-up + favorites + history; `CatalogSync*`. | `LiveTV`, `Live`, `Player`, `Guide`, `Favorites`, `History`, `AddSource`. | `SqliteChannelQuery`, `SqliteCategoryQuery`, `MpvPlayer`, `PlayerView`, `SqliteChannelFavoriteStore`, `SqliteWatchHistory`. | Partially verified | No claim complete Core / Mobile fields + scheduler + matching + rendered parity. | Provider + rendered + EPG + profile test. See [Live TV](Live-TV). |
| Movies | `MovieEntity`, VOD metadata / artwork / profiles / favorites / progress / history / downloads; `XtreamSyncer`, `M3uSyncer`, `StalkerSyncer`. | `Movies`, `MovieDetail`, search / category / sort / grid-list / downloads / resume; Core. | `MoviesView`, `MovieDetailView`, `VodLibraryService`, `SqliteVod*`, `VodDownload`. | Partially verified | Field population + metadata + scheduler + rendered + download + provider native key differences. | Real provider + rendered + resume + download test. See [Movies](Movies). |
| Series + episodes | `SeriesEntity`, `EpisodeEntity`, `SeasonEntity`, `XtreamSyncer`, `M3uSyncer`, `StalkerSyncer`, `EpisodeOrder`, `VodEpisodeMerge`, lazy episodes. | `Series`, `MovieDetail`, `Episode`, `Season`, `PlayerScreen`, next / previous + resume / restart. | `VodTitle`, `VodEpisode`, `SqliteVod*`, `MoviesView`, `PlayerView`, `MoviesView.FindNextEpisodeAsync`. | Partially verified | No separate `Season` table; no claim full episode reconstruction + season art + provider `is_series` + next/previous + resume-or-start-over parity; `_vodNext` caller-supplied. | Real series + episode order + resume + next test. See [Series](Series). |
| Catalog query + filtering | `SyncSupport`, DAOs, `CatalogText`, `CategoryVisibility`, `VodCategoryVisibility`, `Kids`, paging, `SortOrder`; global search `SearchReader.ftsQuery` -> `ChannelDao.searchListDetailedFts` (`channels_fts MATCH`), `MovieDao.searchListFts` / `SeriesDao.searchListFts` (`movies_fts` / `series_fts MATCH`), substring LIKE fallback when `ftsQuery` is `null`. | `Movies`, `Series`, `Live`, `Guide`, `Customize`, `SourceFilter`, `Paging`; global search delegates to Core `SearchReader` (`SearchViewModel`, UI gate `MIN_QUERY = 2`). | `MobileChannelQuery` (W8-1/W8-2): global channel search via `channels_fts MATCH` (`FtsQuery.Build` port) with `nameSearch` LIKE fallback; `MobileVodQuery` (W8-3/W8-4 @ `e5382fcf1ae105601bf6faf308626d6ef558c7ad`): All-categories search via `movies_fts` / `series_fts MATCH` (`VodFilter.GlobalSearch`, set only by `VodLibraryService`; `CountAsync` mirrors it) with folded LIKE fallback, category / Favorites / History keep folded LIKE substring with literal `%` / `_` / `\` escaping (`CatalogText.LikePattern` + `ESCAPE '\'`); `SqliteCategoryQuery`, `CategoryVisibility`, `VodCategoryVisibility`, `KidsChannelQuery`. | Partially verified | No auto match verified; schemas + key + query + paging + filter + ordering differences. Channel/VOD search expression/fallback semantics verified against upstream at SQL/test level (filtered runs @ `e5382fc`: `FtsQueryTests` 33/33, storage FTS/LikeEscaping 91/91; no full end-to-end LIKE-vs-FTS channel comparison yet); Windows keeps keyset `(sortKey, sourceId, remoteId)` pagination/order instead of upstream `nameKey` + `LIMIT` cap, Guide-scoped search remains LIKE (spaces-only search yields zero rows, pre-existing), global search intentionally loses mid-word substring (upstream prefix-AND semantics), and Windows has no 2-character minimum-query gate. Status unchanged. | Query test matrix + end-to-end LIKE-vs-FTS comparison. See [Catalog and Synchronization](Catalog-and-Synchronization#catalog-queries-and-filtering). |
| Source re-sync + prune | `SyncManager`, `SyncScopeChoice`, `SyncContentTypes`, `Prune*`, `removeMissing` equivalent, `SourceEditor`. | Per-source re-sync + scope + `SyncRemainder`. | `ResyncSourceAsync`, `SyncScope`, `Prune*`, `removeMissing`, `Xtream*`, `M3u*`, `Stalker*`. | Partially verified | Provider-specific prune + shrink + empty/partial + `Off`/`Later` + scheduling + stable key differences. | Full provider re-sync matrix. See [Catalog and Synchronization](Catalog-and-Synchronization#re-sync--synchronization-rules). |
| Provider auto refresh | `PlaylistRefresh`, `AutoRefresh`, `CatalogSyncScheduler`, `EpgSyncScheduler`, startup + foreground + WorkManager + `CatalogBackfill`. | `PlaylistRefresh`, `EpgRefresh`, `WorkManager`, `AutoRefresh`, `Manual`, `Startup`, intervals. | `PlaylistPreferences`, `RefreshDuePlaylistsAsync`, `RefreshDueEpg*`, startup only. | Partially verified | Windows no verified recurring scheduler / foreground recheck / WorkManager; startup-only. | Long-running + restart + network test. See [Background Tasks](Background-Tasks). |
| Playback | `PlayerCore`, `Mpv`, `ExoPlayer`, `PlaybackState`, `PlaybackRequest`, `PlaybackSpeed`, `SubtitleStyle`, `MpvStartLadder`, `LiveReconnectPolicy`, `PlaybackPreferences`, `DrmPolicy`. | `PlayerScreen`, `PlayerSourcesSheet`, `PlayerControls`, `PlayerPreferences`, dual engine + PiP + Multiview + SoundOnly + sleep + downloads + Catch-up. | `MpvPlayer`, `PlayerView`, `MpvHost`, `Playback*`, single mpv + optional external. | Partially verified | No ExoPlayer; no PiP / Multiview / SoundOnly claim; no DRM; fewer player features; source / catch-up nuances; **external-player ordering discrepancy**. | Real rendered + stream + track + speed + subtitle + reconnect test; explicitly review DRM + external ordering. See [Playback and EPG](Playback-and-EPG). |
| DRM | `DrmPolicy`, scheme retention according Core tag; no key retention in verified Windows contract; upstream `DrmConfig` verified in Core `M3uSyncer`. | `Drm` pending validation in Mobile README **not proof unsupported**; `DrmConfig` passed by Core in inspected `M3uSyncer`. | `DrmScheme`, `DrmPolicy`, `channels.drm_scheme`, no key; recognized non-`None` schemes refused in `MpvPlayer`; verified `Unknown`→`DRM`→`None` name round-trip discrepancy; external-player ordering discrepancy. | Partially verified | No verified DRM-enabled playback in Windows; not unconditional refusal of every raw scheme; no claim upstream Mobile unsupported; no claim upstream Core has no DRM because inspected `M3uSyncer` passes it. | Real DRM provider + license handling only if scope changes; no key material in Wiki. |
| Catch-up + timeshift | `CatchupUrl`, `CatchupResolver`, `ArchiveGuidePlan`, `CatchupJumps`, Xtream + Flussonic + XtreamStyle + custom templates + `CatchupPreferHls`. | `Catch-up`, `Timeshift`, `Guide`, `Player`, `Prefer HLS`, timezone. | `CatchupResolver`, `CatchupUrl`, `ArchiveGuidePlan`, `CatchupJumps`, `Xtream`, `M3U`, `GuideView`, `PlayerView`. | Partially verified | Source `Catchup*` population + `GuideView` vs `PlayerView` + `CatchupPreferHls` + `GiveUpMs` + `CatchupCorrectionMin` + provider `CatchupType` + external differences. | Real Xtream / Flussonic / XtreamStyle / M3U / XMLTV / Stalker archive tests. See [Playback and EPG](Playback-and-EPG#catch-up-and-timeshift). |
| Xtream EPG | `EpgSyncer`, Xtream `ShortEpg`, `Schedule`, `Catchup`, `ArchiveGuidePlan`, `CatchupUrl`. | `Guide`, `EpgSources`, `Catchup`, `Timezone`, Xtream EPG. | `RefreshXtreamEpgAsync`, `ShortEpgAsync`, `ScheduleAsync`, `ArchiveGuidePlan`, `CatchupUrl`. | Partially verified | No claim exhaustive `get_simple_data_table` + `get_short_epg` + XMLTV + scheduling + matching + retention parity. | Real Xtream schedule / archive / timezone test. See [Playback and EPG](Playback-and-EPG#epg-overview). |
| Stalker EPG | `StalkerEpgLoader`, `StalkerEpgSource`, `get_epg_info`, `ChannelMap`, `EpgMatcher`, `EpgAutoMatcher`, `adoptPortalXmltvUrl`. | `Guide`, `EpgSources`, `Match`, `Review`, counts, timezones. | `StalkerEpgSource`, `StalkerEpgParser`, `ChannelMap`, `EpgPriority`, `SqliteEpg*`. | Partially verified | No verified XMLTV adoption / auto matching / review / source-specific catch-up / scheduling; `StalkerEpgMappingException`, partial / failed pages. | Real portal + matching + XMLTV + `ChannelMap`. See [Stalker Integration](Stalker-Integration#epg). |
| Standalone XMLTV | `Xmltv`, `EpgSourceStore`, `FeedDedupe`, `EpgPriority`, `EpgMatcher`, `EpgAutoMatcher`, `Match`, `Review`. | `EPG URL`, `EpgSources`, `XMLTV`, `Match`, `Review`, `Auto-match`, per-feed counts + timezone. | `XmltvEpgSource`, `EpgFeed`, `SqliteEpgFeedStore`, `EpgPriority`. | Partially verified | Reduced XMLTV fields; no auto match verified; no `<channel>` icon / `<category>` / episode number / catch-up / subtitle etc.; DTD ignore; feed registration nuances. | Real XMLTV + matching + preview + feed order + counts. See [Playback and EPG](Playback-and-EPG#xmltv-details). |
| EPG retention + priority | `EpgRetention`, `EpgPriority`, `EpgSourceOrder`, `Sync`; verified Windows retention `7d`. | `Epg`, `EpgSources`, `Match`, `Review`, `Counts`, `Timezone`. | `SqliteEpgStore.RetentionMs`, `EpgPriority`, `epg_feeds.sort_order`, `fetched_at_ms`, `epg_source_id`. | Partially verified | No claim full historical archive retained; retention `7 days` verified; feed order + source rules need test. | Boundary test + real feeds. See [Cache Management](Cache-Management). |
| `PlayerView` Now / Next + Guide | `LiveEpgReader`, `EpgNowNext`, `Guide`, `GuidePriority`, `GuideMatch`. | `GuideViewModel`, `OnNow`, `Grid`, `Timeline`, `Category`, `Profile`, `Match`, `Review`. | `PlayerView`, `GuideView`, `SqliteProgrammeQuery`, `GuideCell`, `GuideGroup`. | Partially verified | `PlayerView` uses `StreamAsync` not `EpgPriority`; no On Now / Timeline verified; no profile-specific EPG; `KidsChannelQuery.ListEpgKeysAsync` nuance. | Rendered + matching + profile test. See [Playback and EPG](Playback-and-EPG#guide--now--next). |
| Local Sync | `LocalSyncManager`, `LocalSyncClient`, `LocalAutoSync*`, `MergeEngine`, `PairingState`, `Hmac`, `SyncProtocol`, `SyncScope`, `EntityVersion`, `Backup`. | `LocalSyncViewModel`, `LocalAutoSyncViewModel`, `AddSourcePage`, `PairDevice`, `SyncDevices`, `Backup`. | `SyncCoordinator`, `SyncEndpointHandler`, `MergeEngine`, `OwnBackup`, `Pairing`, `Hmac`, `SyncPreferences`, `F2*`. | Partially verified | Protocol + ports + sections + source facts + scheduling + merge + backup schema differences. | Real Core + Mobile peer round-trip + `.own`. See [Catalog and Synchronization](Catalog-and-Synchronization#local-sync). |
| Backup + restore | `OwnBackup`, `.own`, `CoreBackupJson`, `BackupSection`, `AssetFileStore`, `Schema`, `Merge`. | `.own`, backup + restore + selection + password + remote/share verified in Mobile README. | `OwnBackupPayloadCodec`, `CoreBackupJson`, `AssetFileStore`, `SyncPayloads`, `MergeEngine`, `F2*`. | Partially verified | Pre-1.0 schema + section + `CoreBackupJson` + asset + encrypted + merge details; no claim full interoperability tested. | Real `.own` round trip + Core + Mobile. See [Application Data Flow](Application-Data-Flow#backup-flow). |
| Profiles + kids + PIN | Profiles + kids + PIN + `PinGate`, `Profile`, `ProfilePin`, locked categories. | Profiles + kids + locking + per-profile; PIN + kids categories. | `ProfileManager`, `PinGate`, `ProfilePin`, `IsKids`, `Vod*`, profile-specific state. | Partially verified | Scope + `vod_locked_categories` + `sync_facts` + PIN recovery + PIN reblock + source sharing details. | Real profile + PIN + kids test. See [State Management](State-Management#profiles). |
| Windows UI | Core UI `Stage` + palette + localized strings; no WPF shell. | Compose `Stage`, `Shell`, `AddSource`, `More`, `Player`, `Guide`, navigation, `Koin`, `WorkManager`. | WPF `MainWindow`, `PlayerView`, `Settings`, `More`, `Sports`, `Guide`, `Movies`, `Series`, `LocalSync`. | Partially verified | Framework + feature + scheduling + rendered + visual differences. | Rendered + accessibility + keyboard + screenshot comparison. See [Windows Architecture](Windows-Architecture). |
| Localization | OwnTV_Core resources + translation catalog. | 26 languages in Mobile README + Core + Compose; `R`; `Weblate`. | `.resx`, `TranslationSource`, `AppLanguages`, satellite `Strings.*`. | Partially verified | No claim 26; no claim complete key / layout / right-to-left / translation-quality parity; verified fallback current→Portuguese→key. | Key diff + placeholder + rendered + language test. See [Localization](Localization). |
| Recordings + reminders | `Recording*`, `Reminder*`, schedules + `Capture`, `LeadMinutes`, `LocalRecording`, `Recorder`. | Recording + downloads + reminders in Mobile README; `Reminder`, `Recording`. | `RecordingManager`, `RecordingEngine`, `recording_schedules`, `local_recordings`, `reminder_fired`, `Capture`, `LeadMinutes`. | Partially verified | No real recording + scheduler + DRM + restart + provider + rendered test; no claim full upstream recording parity. | Real recording + schedule + restart test. See [Background Tasks](Background-Tasks#recordingmanager). |
| Downloads | `VodDownload`, `DownloadRules`, `ConnectionRamp`, `TransferRate`, `DownloadErrors`, `ProviderCaps`. | `Downloads`, `VodDownload`, pause + resume + retry + speed + free-space + export. | `VodDownloadService`, `SqliteVodDownloadStore`, `VodDownload`, `MaxTransferAttempts`, `WifiOnly`, `ConnectionRamp`, `ProviderCaps`. | Partially verified | No claim free-space / export / restart test / full provider retry / `create_link` refresh; verified provider refusal retry `429` / `458`, max `3`, restart rules. | Real download + restart + retry + range + speed test. See [Movies](Movies#downloads). |
| Sports | `Sports*`, `SportsConfig`, `SportsCatalog`, `SportsRules`, `SportsBackupFacts`. | `SportsView`, `Sports`, `Match`, `Standings`, `Calendar`, `Multiview`, `SportsNotifier`. | `Sports`, `SportsService`, `SportsNotifier`, `EspnSportsSource`, `FileSports*`. | Partially verified | No claim full sports + multiview + calendar + standings + scheduler + rendered + cache parity. | Real provider + rendered + test. See [Component Responsibilities](Component-Responsibilities). |
| Trending + Home | `Trending*`, `Home`, `Tmdb`, `ProviderCatalogMetadata`, `VodMetadata`. | `Home`, `Trending`, `Keep watching`, `Favorites`, `History`, `Hero`. | `TrendingService`, `HomeLibraryService`, `VodMetadata`, `SqliteTrendingStore`. | Partially verified | `HeroVersions` rendered but **Planned / not implemented**; no claim full Home parity. | `HeroVersions`, version data + click + rendered test. See [Known Limitations](Known-Limitations). |
| Updates + backup packaging | GitHub Releases in Mobile perhaps; Core updater separate. | `Downloads`, `Update`, `About`, backup. | `GitHubReleaseSource`, `UpdateDownloader`, `UpdateWindow`, `publish-portable`, `OwnBackup`. | Partially verified | `UpdateDistribution.UpdatesEnabled=false`; no packaging test; version `0.3.3`; no claim installer. | Real release + portable + update test if re-enabled. See [Build and Testing](Build-and-Testing). |

## Verified new parity differences discovered during inspection

1. **Explicit `live` comment vs actual conditions.** Windows `M3uEntry.IsVod`
   comment says explicit `live` always wins; inspected implementation checks
   `IsSeries`, `type` / `tvg-type` `vod` / `movie`; untagged progressive /
   movie-group classification requires `Type==null && TvgType==null`. Explicit
   `live` `type` / `tvg-type` blocks the untagged progressive branch and keeps
   otherwise untagged video Live, but contradictory `series`, `vod`, `movie`
   tags still trigger VOD. No literal `live` check exists. Verified upstream
   Core `core-1.0.72` `M3uParser` has corresponding conditions +
   `M3uVodByExtensionTest` explicit `tvg-type="live"` test. This corrects an
   incomplete inspection; not a Windows vs Core behavior difference for the
   verified explicit-live case. Source comment isn't rewritten; no app change.
2. **External-player DRM ordering discrepancy.** `PlayerView.StartPlaybackCoreAsync`
   checks `ShouldUseExternalPlayer` first; `ShouldUseExternalPlayer` doesn't check
   `DrmScheme`; `MpvPlayer.OpenAsync` checks DRM only on in-app route. Source
   inspection doesn't prove DRM refusal happens before external launch. No
   change made.
3. **Source update doc contradiction.** `AppServices.UpdateSourceDetailsAsync`
   XML doc says blank name/address keeps current, but called
   `UpdatePlaylistSourceAsync` rejects blank name and converts blank URL to null.
4. **`XtreamClient` credential-persistence comment contradiction.** Interface
   comment says credentials never persisted / logged; actual `Source`,
   `CatalogWriter`, SQLite store Xtream `Username`, `Password`, provider URLs;
   verified source precedence. No secret value shown.
5. **`CatchupButton` availability vs output.** `PlayerView` enables controls on
   source / channel conditions, but `PlayCatchupAsync` requires `CatchupResolver`
   output; `GuideView` separately checks `Programme.CatchupUrl`. No claim
   rendered button implies working provider archive.
6. **`PlayerView` EPG priority nuance.** `SqliteProgrammeQuery.StreamAsync`
   returns raw overlaps; `ListAsync` applies `EpgPriority`. `PlayerView.LoadEpgAsync`
   uses `StreamAsync`, not `EpgPriority`.
7. **`KidsChannelQuery` nuance.** `ListEpgKeysAsync` doesn't filter kids in
   verified implementation; `ListGuideChannelsAsync` does. `GuideView` uses latter.
8. **`GiveUpMs`.** persisted + clamped + backed up + shown in relevant source
   paths, but no verified runtime consumer in inspected source.
9. **`CatchupPreferHls`.** Xtream uses it; verified M3U `CatchupResolver`
   doesn't pass it to `CatchupUrl.ForM3u`.
10. **Scheduler gap.** Upstream Core verified `AutoRefresh` + WorkManager;
    Windows verified startup-only + explicit manual + in-process local sync;
    no recurring provider scheduler.
11. **No auto match.** Upstream Core verified `EpgAutoMatcher`; no corresponding
    Windows `EpgMatcher`, `EpgAutoMatcher`, matching UI, or review page found
    in inspected relevant source.
12. **`SourceConnectionTester`.** only M3U + Stalker supported; Xtream returns
    `Unsupported`; no claim provider-specific Xtream test in this class.
13. **DRM `Unknown` scheme round-trip.** `DrmPolicy.IsUnsupported` returns
    true for every enum scheme other than `None`, but `MpvPlayer` applies
    `DrmPolicy.Parse`. `DrmPolicy.Name(DrmScheme.Unknown)` returns `DRM`, which
    `DrmPolicy.Parse("DRM")` maps to `None`; `M3uPlaylistParser` can emit `DRM`
    for explicitly declared unrecognized Kodi `license_type`. Verified source
    ordering means generated `Unknown` wouldn't trigger in-app refusal. No key
    material is added; no change made.
14. **No ADRs** recorded in repo / Wiki; no minor ADRs created.

## Known limitations + unknowns

- **Unknown** cells mean not established from inspected evidence; **not** proof
  feature absent / present. **Partially verified** means only listed parts
  checked. No real external provider, rendered WPF, real device, DRM, live EPG,
  packaging, local peer, scheduler test. Full automated tests passed in actual
  run; no claim live parity. See [Known Limitations](Known-Limitations),
  [Known Differences](Known-Differences).
- No claim `Inferred` inference as fact. No invented tests, fields, protocols,
  versions, SHAs, line numbers, APIs, sources. No unsupported “complete parity”.
- No app source modified. No commit / push. No secrets.

## Source references

- **Windows:** [`AppServices`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/AppServices.cs); provider importers; `Sqlite*`; `PlayerView`; `MpvPlayer`; `M3uPlaylistParser`; `Xtream*`; `Stalker*`; `Epg*`; `Sync*`; `Backup*`; `Migrations`; tests; `README`; `THIRD_PARTY_NOTICES`; `ToDo`; commit `218de57d3ce244249932bf09d3dd0048e02dea30`.
- **Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, immutable pinned repository paths; exact inspected local file paths listed per page; `core/src/main`, `core/src/test`, `player-core`, `CHANGELOG`, `LICENSE`.
- **Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/src`, `app/build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`, `build.gradle.kts`, `README`, `CHANGELOG`, `LICENSE`.
- Build validation actually run in this task; see [Build and Testing](Build-and-Testing). No Wiki claim based solely on generated binaries.

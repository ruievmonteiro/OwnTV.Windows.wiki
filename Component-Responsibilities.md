# Component Responsibilities

## Purpose

Assign verified responsibilities and boundaries among OwnTV.Windows components,
including callers, dependencies, persistence, HTTP, errors, cancellation, tests,
and upstream attribution where relevant.

## Overview

| Component | Owns | Does not own / verified boundary |
|---|---|---|
| `OwnTV.Core.Domain` | `Source`, `Category`, `Channel`, `ChannelId`, `Programme`, `Profile`, `VodTitle`, `VodEpisode`, `VodKey`, `VodMetadata`, `VodProgress`, `VodDownload`, `EntityVersion`, `SyncScopeChoice`, `DrmScheme`, EPG feed model location in `OwnTV.Core.F2`, shared enums | No repository, network, file, UI, or platform code in Core. A property does not prove runtime behavior. |
| `OwnTV.Core.Ports` | Contracts `IProfileRepository`, `ISourceRepository`, `IChannelQuery`, `IProgrammeQuery`, `ICategoryQuery`, `ICatalogStats`, `IPlaylistImporter`, `IEpgStore`, `IEpgFeedStore`, `IXmltvEpgSource`, `ICatchupResolver`, `IStalkerPortalSource`, `IStalkerCatalogImporter`, `IStalkerVodSource`, `IVodQuery`, `IVodWriter`, `IVodLibraryStore`, `IVodDownloadStore`, `ITmdbVodClient`, `ISyncStateStore`, `ISyncPayloadStore`, `IPlaybackService`, Core-adjacent playback ports are in Application | No concrete persistence or provider implementation. |
| `OwnTV.Core.F2.Xtream` | `XtreamAccount`, `XtreamUrl`, Xtream JSON parsing, `XtreamM3uLink`, `XtreamCatalogParser`, `XtreamAccountDetails`, Xtream stream/catalog records | No `HttpClient`; Windows `XtreamClient` performs requests. `XtreamUrl` constructs URLs but construction alone proves no provider accepts them. |
| `OwnTV.Core.F2.EpgFeeds` | `EpgFeed`, `EpgPriority`, `FeedDedupe`, `EpgFeedJson`, `EpgFeedMerger`, `CatchupUrl`, `CatchupJumps`, `ArchiveGuidePlan`, `EpgSyncStatus` relationships where applicable | No XMLTV download; Windows `XmltvEpgSource` fetches. No key material. |
| `OwnTV.Core.Playback` | `DrmPolicy`, `DrmScheme`, `LiveBufferPolicy`, `LiveReconnectPolicy`, `PlaybackSpeed`, `SubtitleStyle` shared rules | No mpv calls; `MpvPlayer` applies policy. Unsupported DRM never becomes unprotected playback. |
| `OwnTV.Application.Profiles` | `ProfileManager`, profile switching/creation/update/delete, PIN checks, `KidsChannelQuery`, kids adult-category filtering | No direct SQL; uses `IProfileRepository`; no claim all per-view PIN checks are centralized. |
| `OwnTV.Application.Vod` | `VodLibraryService`, `VodFilter`, snapshot/page assembly, metadata merge, favorites/hidden/progress, `VodEpisodeMerge`, `EpisodeOrder`, `VodDownloadService`, `HomeLibraryService`, `TrendingService`, `VodPlaybackSnapshot` | No concrete DB; `SqliteVodQuery`, `SqliteVodLibraryStore`, `SqliteVodWriter`, `SqliteVodDownloadStore` implement persistence. |
| `OwnTV.Application.Playback` | `TheIntroDbClient`, playback-related application support; `IPlaybackService`, `IPlaybackUrlResolver`, `IVodPlaybackResolver`, `ResolvedPlayback`, `PlaybackRequest`, `PlaybackState`, `PlaybackCapabilities`, `SkipSegment`, `SkipKind`, `StreamInfo`, `IPlaybackDiagnostics`; `PlayerSettings` | No rendering HWND creation; WPF `MpvHost`. No protected-content fallback. |
| `OwnTV.Application.Recording` | `RecordingManager`, `RecordingEngine`, scheduling / firing logic, recording ports and errors | No claim recordings replace provider catch-up; separate `recording_schedules`, `local_recordings`, `reminder_fired`. |
| `OwnTV.Application.Sports` | Sports service, matching, notifications, provider-neutral sports workflows | Sports was inspected structurally, not exhaustively tested against live ESPN; source notes independent reimplementation. |
| `OwnTV.Infrastructure.Storage` | SQLite connection, schema migrations, transactions, repositories, queries, VOD, EPG, settings, profiles, sync, recordings, downloads, caches, `AssetFileStore`, app data helpers; file locations | No ORM; direct `SqliteConnection`; no real-user database reads for this documentation. |
| `OwnTV.Infrastructure.Catalog` | M3U parse + import + VOD, Xtream client + import, Stalker import wrapper, XMLTV, source filters / repair, TMDB, ESPN, provider catalog mapping, catch-up-related persistence inputs | Provider I/O lives here, not Core; `CatalogWriter` owns SQL + transaction for live imports; `SqliteVodWriter` owns VOD transactions. |
| `OwnTV.Infrastructure.Stalker` | Stalker API base / URI construction, portal client, MAC + token + optional login + device identity, channels / genres, live `create_link`, VOD paging + `create_link`, episodes, EPG, art | No guarantee every portal implements all optional endpoints; failed optional genres have fallbacks; other failures follow verified error paths. |
| `OwnTV.Infrastructure.Network` | App-wide `HttpClient` construction, HTTP proxy, custom DNS, bounded DNS / stale answers, DNS-over-HTTPS, MPV network options; `NetworkRedaction` in Core | No per-source proxy; no SOCKS; no proof provider traffic is permitted. |
| `OwnTV.Infrastructure.Updates` | GitHub release checking, release asset downloading; `UpdateInfo`, version parsing in Core | `UpdateDistribution.UpdatesEnabled` is currently `false`; no publish; repository comments mention private repo. |
| `OwnTV.Backup.Own` | `.own` container read/write, encrypted container handling, asset paths, Core backup JSON conversion, schema version constants, `FormatConstants`, `AssetPaths`, `CoreBackupJson`, `OwnBackupPayloadCodec` | Backup container support does not imply local SQLite at-rest encryption. |
| `OwnTV.Sync.Local` | Pairing, HMAC, discovery, protocol versions, local server, sync routes, `.own` envelope exchange, merge, conflict/version stamps, `EntityVersion`, sync scope, `SyncCoordinator`, provider-source snapshots contributed by AppServices | Provider catalog itself is not all inside `Sync.Local`; AppServices contributes `F2BackupFacts`, `SportsBackupFacts`, source payloads. |
| `OwnTV.Player.Mpv` | Native libmpv lifecycle, `wid`, rendering options, `gpu` + D3D11 + `auto-safe`, event observation, property mapping, `PlaybackState`, speed, seek, volume, subtitles, skip, stream info, `MpvStartLadder`, error translation, disposal | No WPF controls; `MpvHost`. No DRM; no second engine; no network retry ladder for provider refusal. |
| `OwnTV.Desktop.App.Views` | `MainWindow`, `PlayerView`, `LiveView`, `GuideView`, `MoviesView`, `MovieDetailView`, `More*`, `SettingsView`, `SourceConnectionTester`, `ChannelLogos`, `VodArtwork`, `HeroImageLoader`, `DownloadsView`, `LocalSyncView`, `SportsView`, `UpdateWindow`, dialogs | Views call AppServices / Core; not all UI controls imply backend support; `HeroVersions` explicitly unimplemented. |
| `OwnTV.Desktop.App.AppServices` | Composition root; source add/edit/re-sync/delete; provider imports; EPG refresh; playlist refresh; source unification; profile/settings passthrough; TMDB; local sync; backup; recordings; downloads; CLI support hooks; disposal | Views do not construct infrastructure; AppServices does. No claim all operations are atomic across providers. |
| `OwnTV.Desktop.App.Localization` | `TranslationSource`, `AppLanguages`, `ServiceErrors`, resource manager, culture switching, `.resx`, satellite languages | No claim all strings or all languages reviewed at runtime. Fallback: current culture, Portuguese, key. |
| `OwnTV.Desktop.App.Theming` | `UiThemeService`, palettes, `MobileGlass`, `MobileMotion`, `SquircleShape`, `StagePalette`, `OwnTVPalette`, `StageGlyph`, scale | Styling does not prove feature backend. |
| `AppLogger` / `AppPaths` | Bounded log `erros.log`, verbose flag, data root / portable data, database / assets / logos / artwork / updates paths, `LogPath` | Logs and credentials in local app data are not reproduced. |

## Implementation

### Core versus infrastructure

Core ports are deliberately implemented outside Core. `OwnTV.Infrastructure.Storage`
uses `Microsoft.Data.Sqlite`; no ORM maps domain records. Importers transform
provider records into `CatalogChannelDraft`, `VodTitle`, `VodEpisode`,
`Programme`, `EpgBatch`. `CatalogWriter` validates source fields, resolves /
creates categories, upserts channels, applies name cleanup, prunes according to
caller, preserves source identity. `SqliteVodWriter` upserts titles / episodes,
maintains per-profile state keyed by stable IDs / native IDs, prunes only
requested kinds / sections, invalidates episode cache. `SqliteEpgStore` upserts
programmes, resolves retention, updates provenance / fetched time, applies
ordered feed output downstream.

### Application services

`AppServices` rebuilds `_playlistClient`, `_f2Client`, `_introClient`,
`_sportsClient` from `Proxy`, `Dns`, disposes previous clients. It rebuilds
Xtream / XMLTV / importers / connection testing; source-specific `Referer`,
`UserAgent`, provider options are persisted only where implemented. Events
`CatalogChanged`, `EpgChanged`, `ProgressChanged`, `UiPreferencesChanged`,
`GeneralSettingsChanged`, `ProfilesChanged`, `SportsNotifier.Alerted`,
`RecordingManager.ReminderDue`, `RecordingManager.RecordingChanged` connect
services to views.

### Views

`MainWindow.Navigate` switches `ShellView.Home`, `Live`, `Sports`, `Search`,
`Guide`, `Movies`, `Series`, `Settings`, `More`, `LocalSync`, `MoreLeaf`.
Lazy `SettingsView`. `MoviesView` is reused for `VodKind.Movie` and
`VodKind.Series`. `PlayerView` is in-window; no second player for M3U vs
Xtream vs Stalker. `GuideView` is cached EPG grid. `SettingsView.AddSource*`
creates Xtream / M3U / Stalker sources; per-source edit calls
`AppServices.UpdateSourceDetailsAsync`; playlist refresh uses `PlaylistPreferences`;
EPG uses `SqliteEpgFeedStore`, `AppServices.RefreshEpg*`.

## Execution flow

```mermaid
flowchart LR
    Views[WPF Views] --> Services[AppServices]
    Services --> CorePorts[OwnTV.Core.Ports]
    CorePorts --> Storage[Sqlite* repositories / queries / writers]
    CorePorts --> Catalog[Xtream / M3U / Stalker / XMLTV]
    CorePorts --> Stalker[Stalker provider client]
    Services --> Playback[IPlaybackService + URL resolvers]
    Playback --> Mpv[MpvPlayer]
    Services --> Sync[SyncCoordinator + SyncEndpointHandler]
    Services --> Backup[OwnBackupPayloadCodec + AssetFileStore]
    Storage --> SQLite[(SQLite)]
    Catalog --> Http[HttpClient + NetworkClientFactory]
    Stalker --> Http
    Sync --> HttpSync[Local HTTP + discovery]
```

## Dependencies

Verified dependency direction is documented in [Dependency Graph](Dependency-Graph.md).
Core has no package references. Application depends only on Core. Catalog depends
on Core + Storage. Storage depends on Core + Backup + SQLite. Player depends on
Core + Application. Sync depends on Core + Application. Desktop references all
application / infrastructure projects. No project reference from Core or
Application back to infrastructure or desktop was found.

## Error handling and cancellation

- Feature-specific details are in provider, persistence, playback, sync, and
  source-management pages.
- `CancellationToken` is threaded through provider reads, DB operations,
  playback resolution, EPG, VOD, sync, recordings, downloads; `OperationCanceledException`
  remains cancellation, not an empty successful catalogue.
- Global app exception handling is separate from provider rollback. UI `async void`
  handlers catch and display/log in verified paths but not every caller is
  exhaustively proven.
- No unsupported assumption is made that failed provider calls leave no source
  row in every importer; verified cleanup differs by provider.

## Upstream comparison

| Upstream Core | Upstream Mobile | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `core`, `player-core`; repositories / DAOs; syncers; EPG; playback; backup; Koin. | `app`, `baselineprofile`; Compose; Koin; Core injected artifacts. | `OwnTV.Core`, `OwnTV.Application`, infrastructure, WPF, libmpv. | Partially verified | Windows names and layering are not aliases for upstream classes; feature parity unknown cells. | Do not map components by name alone; inspect called execution paths. |

## Known limitations

- Not every class in every directory was read exhaustively; statements identify
  what was verified, and unknown items are explicitly marked.
- No rendered UI or real provider test; no DRM; no full upstream class-by-class
  comparison.
- `OwnTV.Core` inside Windows is not upstream OwnTV_Core; upstream tag
  `core-1.0.72` was inspected separately.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for listed classes/methods from inspected source; Partially verified for
  breadth of feature coverage.
- [`src/OwnTV.Core`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core)
- [`src/OwnTV.Application`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Application)
- [`src/OwnTV.Infrastructure.Storage`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage)
- [`src/OwnTV.Infrastructure.Catalog`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog)
- [`src/OwnTV.Infrastructure.Stalker`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Stalker)
- [`src/OwnTV.Player.Mpv`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Player.Mpv)
- [`src/OwnTV.Desktop.App`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App)
- Specific called methods: `AppServices.*`, `CatalogWriter.*`, `CatalogImportSession.*`, `SqliteVodWriter.*`, `SqliteEpgStore.ApplyAsync`, `XtreamCatalogImporter.*`, `M3uPlaylistImporter.*`, `StalkerCatalogImporter.*`, `StalkerVodImporter.*`, `MpvPlayer.*`, `PlayerView.*`, `MainWindow.*`, `SettingsView.AddPlaylistAsync`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`.

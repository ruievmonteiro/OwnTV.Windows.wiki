# Domain Model

## Purpose

Document verified Core domain records, identities, enums, invariants, ownership,
relationships, persistence mapping, and usage in OwnTV.Windows at commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

Core namespace `OwnTV.Core.Domain`. Records are immutable; `with` expressions
create changed copies in callers. `readonly record struct` identities are
value types. `Source`, `Category`, `Channel`, `Programme`, `Profile`, VOD records,
sync records are not a one-to-one copy of upstream OwnTV_Core entities. No
field is claimed implemented merely because it exists.

### Core catalog records

| Type | Members | Semantics / callers |
|---|---|---|
| `ChannelId` | `long SourceId`; `string NativeId` | Source-scoped stable native identity. Live native IDs include provider identity + `#` separator in verified importers; EPG key is part before first `#`. `ChannelId` key includes `SourceId`. |
| `Source` | `Id`; `Name`; `Kind`; `Url`; `UpdatedAtUtc`; `ImportOrigin`; `EpgEnabled`; `EpgRefreshHours`; `EpgUseLogos`; `EpgLastSyncUtc`; `EpgStatus`; `EpgChannels`; `EpgProgrammes`; `Username`; `Password`; `UserAgent`; `Referer`; `PreferHls`; `CatchupDays`; `CatchupPreferHls`; `ServerTimeZone`; `GiveUpMs`; `SyncLive`; `SyncMovies`; `SyncSeries` | `Kind` verified `m3u`, `xtream`, `stalker`. Source-level provider + EPG + scope + catch-up config. `UpdatedAtUtc` from SQLite `updated_at_ms`. Provider secrets are domain data but not rendered in this Wiki. `GiveUpMs` persistence must not be confused with runtime use; no runtime consumer verified in inspected source. |
| `Category` | `Id`; `SourceId`; `Name` | Source-scoped category; unique `(source_id,name)`; blank provider group maps to `Sem categoria` in verified catalog session. `CategoryNameFilter`. |
| `Channel` | `Id`; `Name`; `CategoryId`; `StreamUrl`; `LogoUrl`; `IsRadio`; `Catchup`; `CatchupDays`; `CatchupSource`; `CatchupType`; `CatchupCorrectionMin`; `EpgChannelId`; `DirectSource`; `DrmScheme` | Live channel. `StreamUrl` can be direct, provider URL, `stalker:{id}\n{cmd}`; `DirectSource`, `EpgChannelId`, catch-up fields optional. `DrmScheme` stores scheme name only, no key. |
| `Programme` | `ChannelKey`; `StartUtc`; `EndUtc`; `Title`; `Description`; `CatchupUrl`; `SourceId` | `StartUtc` / `EndUtc` `DateTimeOffset`, stored UTC ms; `(channel_key,start_ms)` unique; `ChannelKey` matching EPG id; `SourceId` provenance / feed priority; `CatchupUrl` optional; `Description` optional. Programmes must have `stop > start` in standalone XMLTV verified checks. |
| `Profile` | `Id`; `Name`; `IsKids`; `PinHash` | Per-profile kids / PIN / content filtering. `PinHash` not plaintext PIN; current profile in SQLite. PIN hash algorithm not invented. |
| `EntityVersion` | `UpdatedAtUtcMs`; `DeviceId`; `Deleted` | Local-sync version stamp attached to synchronized facts; `Deleted=true` tombstone. `UpdatedAtUtcMs`, `DeviceId`, `Deleted`. |

### EPG sync enum

`EpgSyncStatus`: `NotSynced=0`, `Connecting=1`, `Synced=2`, `Failed=3`,
`DisabledNoChannels=4`. Unknown stored integer reads back `NotSynced` in
`SqliteSourceRepository.Read`. `EpgFeed` (`OwnTV.Core.F2`) has `Id`, `Name`,
`Url`, `UserAgent`, `LastSyncAtMs`, `LastError`, `SourceId`;
standalone feed IDs are separate provenance and not provider `Source.Id`.
Persistence has `epg_feeds.sort_order`; ordering is returned by `SqliteEpgFeedStore`
and changed by `MoveAsync`, not exposed as `EpgFeed.SortOrder`.

### VOD records

| Type | Members | Semantics |
|---|---|---|
| `VodKind` | `Movie=0`, `Series=1` | Kind column in `vod_titles`; Movies / Series. |
| `VodSort` | `Provider=0`, `Name=1`, `Rating=2`, `Added=3` | Sort choice. |
| `VodKey` | `SourceId`, `NativeId`; `Value="{SourceId}:{NativeId}"`; `Parse`; `TryParse` | Stable title identity inside one catalog source; first `:` separates numeric source id; native id may contain `:`. `Value` used in per-profile item keys. |
| `VodTitle` | `Key`; `Kind`; `Name`; `CategoryName`; `StreamUrl`; `PosterUrl`; `BackdropUrl`; `Year`; `Rating`; `DurationSecs`; `Plot`; `GenresJson`; `AddedAtMs`; `ProviderName` | Movie / series; series `StreamUrl` can be empty; optional artwork / metadata; provider name; `AddedAtMs`. |
| `VodEpisode` | `NativeId`; `SeriesKey`; `SeasonNumber`; `EpisodeNumber`; `Name`; `StreamUrl`; `StillUrl`; `Plot`; `DurationSecs`; `AirDate` | Unique inside series by verified DB key `(source_id,series_native_id,native_id)`. `NativeId` unique inside series per Core comment. Season / episode integers. `EpisodeOrder.Sort`. |
| `VodCategoryInfo` | `Name`; `ProviderName`; `Count`; `Locked` | Category listing and PIN lock. |
| `VodFilter` | `Kind`; `Category`; `Search`; `Sort`; `ProfileId`; `Offset`; `Limit`; `UnlockedCategories`; `KidsOnly` | Paged query. `VodCategoryKeys.All=""`, `Favorites="__favorites__"`, `History="__history__"`; `UnlockedCategories`, profile. |
| `VodSpecialCategory` | `None`, `All`, `Favorites`, `History` | Special-category selector. |
| `VodProgress` | `ProfileId`; `ItemKey`; `PositionMs`; `DurationMs`; `UpdatedAtMs` | Resume / history progress in ms; `ItemKey` stable VOD key / episode key; per profile. |
| `VodMetadata` | `ItemKey`; `TmdbId`; `TitleArtUrl`; `BackdropUrl`; `Overview`; `GenresJson`; `CastJson`; `TrailerKey`; `Rating`; `Year`; `FetchedAtMs`; `LogoUrl` | Provider / TMDB enrichment cached beside catalog; source says “TMDB (or provider) enrichment”. |
| `VodDownload` | `Id`; `ItemKey`; `Title`; `Url`; `TargetPath`; `State`; `Error`; `BytesDone`; `BytesTotal`; `AddedAtMs`; `Provider`; `SpeedBytesPerSec`; `EtaSeconds`; `Connections` | Offline copy; `VodDownloadState.Queued`, `Downloading`, `Paused`, `Completed`, `Failed`. |
| `VodDownloadState` | `Queued=0`, `Downloading=1`, `Paused=2`, `Completed=3`, `Failed=4` | Download lifecycle. |

### Other verified Core models

- `ChannelNameCleanupSettings` controls display-name cleanup; native provider
  identity is not renamed indiscriminately. See `ChannelNameCleanup.Clean`.
- `SyncScopeChoice`: `Now`, `Later`, `Off`. `SyncScopeChoice` per-section
  import; `Off` disables fetch/show; `Later` enabled but not fetched initially
  and background `SyncRemainderAsync` can run.
- `PlaylistImportRequest`, `PlaylistImportProgress`, `PlaylistImportResult`,
  `M3uLibraryImportResult`, `SourceResyncResult`, `CatalogChannelDraft`,
  `CatalogSourceDescriptor`, `CatalogImportSession`; `VodImportRequest`,
  `VodImportResult`, `VodCatalogBatch`, `XtreamImportRequest`,
  `XtreamLibraryImportResult`, `StalkerImportRequest`.
- `PlaybackRequest`, `PlaybackState`, `PlaybackCapabilities`, `PlayerSettings`,
  `ResolvedPlayback`, `SkipSegment`, `SkipKind`, `VodPlaybackSnapshot`,
  `StreamInfo`, `MpvStreamInfo`, `MpvPlaybackError`, `DrmPolicy`.
- `RecordingSchedule`, `LocalRecording`, `Reminder*`, `Recording*`; `Sports*`;
  `Trending*`; `BackupPayload`, `BackupSection`, `Fact`, `SectionData`,
  `MergePolicy`, `MergePreview`, `SyncPreferences`, `SyncProtocolMode`;
  `UpdateInfo`, `UpdateVersion`. These are verified type surfaces, not expanded
  here without feature investigation.

## Relationships

```mermaid
classDiagram
    class Source { +long Id; +string Kind; +string Name; +string Url; +bool SyncLive; +bool SyncMovies; +bool SyncSeries }
    class Category { +long Id; +long SourceId; +string Name }
    class Channel { +ChannelId Id; +long CategoryId; +string StreamUrl; +string Name }
    class ChannelId { +long SourceId; +string NativeId }
    class Programme { +string ChannelKey; +DateTimeOffset StartUtc; +DateTimeOffset EndUtc; +string Title; +long SourceId }
    class VodTitle { +VodKey Key; +VodKind Kind; +string Name; +string CategoryName }
    class VodEpisode { +string NativeId; +VodKey SeriesKey; +int SeasonNumber; +int EpisodeNumber }
    class VodKey { +long SourceId; +string NativeId; +string Value }
    class Profile { +long Id; +string Name; +bool IsKids }
    Source "1" --> "*" Category : SourceId
    Source "1" --> "*" Channel : ChannelId.SourceId
    Category "1" --> "*" Channel : CategoryId
    ChannelId --> Source : SourceId
    Channel --> ChannelId
    Source "1" --> "*" VodTitle : VodKey.SourceId
    VodTitle --> VodKey
    VodKey --> Source
    VodTitle "1" --> "*" VodEpisode : SeriesKey + source + series id
    VodEpisode --> VodKey
    Profile "1" --> "*" VodProgress : ProfileId
```

Mermaid relationships show logical identities; actual SQLite foreign keys differ:
`channels.category_id` has no `ON DELETE`, `vod_episodes` has no FK,
`vod_favorites` / `vod_history` / `vod_progress` keys are not all source FKs.
See [Data Persistence](Data-Persistence.md).

## Invariants verified in source

- `CatalogWriter.EnsureSourceAsync` finds existing source before insert; unique
  display name receives numeric suffix; provider identity matching includes
  `kind`, `url`, `username`; DB unique index `ux_sources_kind_url_account`.
- `CatalogImportSession` rejects duplicate `NativeId` within import; DB primary
  key `(source_id,native_id)`; upsert `ON CONFLICT(source_id,native_id)`.
- `CatalogImportSession.Add` applies `ChannelNameCleanup`, folds `name_search`,
  computes `sort_key`, clamps `catchup_days`, stores optional values; `_versionMs`.
- `CatalogImportSession.ResolveCategory` trims name, uses `Sem categoria`, caches
  category IDs, creates on conflict then re-reads.
- `SqliteVodWriter` uses stable native IDs; title conflict key is
  `(source_id,native_id)`, episode conflict key is
  `(source_id,series_native_id,native_id)`. Provider-title pruning does not
  delete per-profile state in inspected paths; verified `CatalogWriter` source
  deletion retains profile state.
- `VodKey.TryParse` rejects empty, malformed, and non-numeric `SourceId`
  prefixes; it does not require a positive ID. `VodKey.Parse` throws
  `FormatException`. The `SourceId` prefix is numeric.
- `VodFilter.ProfileId` defaults `1`; `VodFilter.Limit` defaults `240`;
  `VodLibraryService.DefaultPageSize=120`; query layer clamps actual limits.
- `Programme` start / end are `DateTimeOffset`, not local-time strings.
  `SqliteEpgStore` stores Unix ms. `XmltvEpgSource.ParseStamp` accepts XMLTV
  timestamps, normalizes UTC, returns null invalid.
- `DrmScheme` can declare `None`, `Widevine`, `ClearKey`, `PlayReady`, `FairPlay`,
  `Unknown`. `DrmPolicy.IsUnsupported` marks every enum scheme other than `None`
  unsupported, but `MpvPlayer` applies `DrmPolicy.Parse`; verified generated
  `Unknown` name round-trip + external dispatch discrepancies. No DRM key
  material is represented.
- `Profile.IsKids`, `Profile.PinHash`, `PinGate`, profile locks are distinct
  from provider credentials and source content.

## Persistence mapping

| Domain | SQLite / file mapping |
|---|---|
| `Source` | `sources`, source fields listed in `Migrations`; `updated_at_ms`, `import_origin`, provider / EPG / catch-up / scope columns. |
| `Category` | `categories`; `source_id`, `name`. |
| `Channel` | `channels`; `source_id`, `native_id`, `name`, `name_search`, `sort_key`, `category_id`, `stream_url`, `logo_url`, `is_radio`, `version_ms`, `version_device`, `deleted`, `catchup`, `catchup_days`, `catchup_source`, `catchup_type`, `catchup_correction_min`, `epg_channel_id`, `direct_source`, `drm_scheme`. |
| `Programme` | `epg_programmes`; `channel_key`, `start_ms`, `end_ms`, `title`, `description`, `catchup_url`, `epg_source_id`, `fetched_at_ms`. |
| `Profile` | `profiles`; `is_kids`, `pin_hash`, `is_current`. |
| `VodTitle` | `vod_titles`; `kind`, `native_id`, `category_name`, `stream_url`, artwork, year/rating/duration, `genres_json`, `added_at_ms`, `provider_name`, `name_search`, `sort_key`, `episodes_synced_at`. |
| `VodEpisode` | `vod_episodes`; `series_native_id`, `native_id`, `season_number`, `episode_number`, `name`, `stream_url`, `still_url`, `plot`, `duration_secs`, `air_date`, `name_search`, `sort_key`. |
| `VodProgress` | `vod_progress`; `profile_id`, `item_key`, `position_ms`, `duration_ms`, `updated_at_ms`. |
| `VodMetadata` | `vod_metadata`; `item_key`, `tmdb_id`, `title_art_url`, `backdrop_url`, `overview`, `genres_json`, `cast_json`, `trailer_key`, `rating`, `year`, `fetched_at_ms`, `logo_url`. |
| `VodDownload` | `vod_downloads`; `item_key`, `title`, `url`, `target_path`, `state`, `error`, `bytes_done`, `bytes_total`, `added_at_ms`, `provider`, `speed_bps`, `eta_seconds`, `connections`. |
| `EntityVersion` / facts | `sync_facts`; `section`, `entity_key`, `json`, `updated_at_ms`, `device_id`, `deleted`. |
| `EpgFeed` | `epg_feeds`; `id`, `name`, `url`, `user_agent`, `last_sync_ms`, `last_error`, `sort_order`, `source_id`. |
| `ChannelFavorite` | `SqliteChannelFavoriteStore`; shared `sync_facts` section `Favorites`; key `ChannelFavoriteKeys.Build(profileId, channelKey)`, JSON `name`, `updated_at_ms`, `device_id`, `deleted`. |

Live favorites intentionally reuse replicated facts rather than a separate
store. See [Data Persistence](Data-Persistence.md).

## Error handling

- Construction helpers throw `ArgumentException`, `ArgumentNullException`,
  `InvalidOperationException`, `FormatException` for invalid required inputs.
- `VodKey.Parse` invalid key throws; `TryParse` returns false.
- SQLite constraints protect identity / required fields; transactions roll back
  uncommitted import; source-specific rollback restores or removes only verified
  partial work.
- Unknown enum numeric values fall back only where code explicitly maps them
  (`EpgSyncStatus` example); no universal enum coercion is assumed.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Kotlin data classes / Room entities; `SourceEntity`, `ChannelEntity`, `MovieEntity`, `SeriesEntity`, `EpisodeEntity`, `CategoryEntity`, `Epg*`, profile; source IDs + remote IDs; separate movie/series tables; backup schema v28. | Mobile consumes Core contracts; no separate Mobile domain copy verified in shell. | Consolidated `VodTitle` for movie/series, shared `channels`, shared source; `VodKind`; SQLite; `Catalog*`. | Partially verified | Names and relationships differ; Windows field set smaller / differently shaped; no source-compatible mapping. | Compare field-by-field for specific migration or porting task. |

## Known limitations

- `GiveUpMs` persisted but no runtime consumer verified in inspected source.
- Full upstream field parity not claimed; upstream Room schema was listed in
  `core/schemas` but not exhaustively diffed.
- No rendered UI / real provider validation; no secrets included.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for listed members; Partially verified for upstream field parity.
- [`src/OwnTV.Core/Domain/Domain.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/Domain/Domain.cs) — `ChannelId`, `Source`, `Category`, `Channel`, `Programme`, `Profile`, `EntityVersion`, `EpgSyncStatus`.
- [`src/OwnTV.Core/Domain/Vod.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/Domain/Vod.cs) — `VodKind`, `VodSort`, `VodKey`, `VodTitle`, `VodEpisode`, `VodCategoryInfo`, `VodFilter`, `VodSpecialCategory`, `VodProgress`, `VodMetadata`, `VodDownload`, `VodDownloadState`.
- `src/OwnTV.Core/Domain/{ChannelNameCleanup,EpisodeOrder,VodEpisodeMerge,SyncScopeChoice}.cs`.
- `src/OwnTV.Core/Ports/{Repositories,Queries,Epg,VodPorts,IPlaylistImporter,ChannelFavorites}.cs`.
- `src/OwnTV.Core/F2/{EpgFeeds,Xtream,Ports}.cs`.
- `src/OwnTV.Application/Ports/IPlaybackService.cs`; `src/OwnTV.Application/Ports/IPlaybackUrlResolver.cs`.
- `src/OwnTV.Infrastructure.Storage/Migrations.cs`; `CatalogWriter.cs`; `CatalogImportSession.cs`; `SqliteVodWriter.cs`; `SqliteEpgStore.cs`; `SqliteSourceRepository.cs`; `SqliteChannelFavoriteStore.cs`.
- Relevant tests `XtreamCatalogParserTests`, `M3uPlaylistParserTests`, `CatalogStorageTests`, `VodWriterResyncTests`, `EpgPersistenceTests`, `ProfileManagerTests`, `ChannelFavoriteStoreTests`, `VodDownloadPersistenceTests`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, domain / database entities, `core/schemas`, tests.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, consumption of Core contracts.

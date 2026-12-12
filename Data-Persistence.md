# Data Persistence

## Purpose

Document verified SQLite database, schema, transactions, keys, fields, locations,
credential handling, caches, retention, backup relationships, error handling,
migrations, tests, and upstream differences at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

`StorageDatabase` owns one SQLite file; no ORM. Connections are created per
operation with `SqliteConnection`, `ReadWriteCreate`, private cache, pooling,
default timeout `15`. `StorageDatabase.Path` full path. `AppPaths.DatabasePath`
is `DataRoot/owntv.db`. `AppPaths.DataRoot` uses `portable.txt` next to executable
to select `data/`; otherwise `%LocalApplicationData%\OwnTV`. `AppDataPaths.PortableMarker`
is `portable.txt`; `DataFolder` is `data`. `AppPaths` exposes `AssetsRoot`,
`LogosRoot`, `ArtworkRoot`, `UpdatesRoot`, `LogPath`. `AppServices` exposes
`DownloadsDirectory` and `RecordingsDirectory`; construction uses the directory
containing `Database.Path` (normally `DataRoot`, since `DatabasePath` is
`DataRoot/owntv.db`) + `downloads` / `recordings`.

### SQLite connection pragmas

Every `OpenAsync` executes:

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;
PRAGMA temp_store = MEMORY;
```

Connection string uses `Mode=ReadWriteCreate`, `Cache=Private`, `Pooling=true`,
`DefaultTimeout=15`. Schema changes require migrations; shipped migrations are
not edited. `MigrateAsync` applies pending ordered migrations in one transaction,
uses `PRAGMA user_version`, already-applied replay handling. Current highest
migration is `20`. See [Database Migrations](Database-Migrations).

## Schema

At migration version `20`, 26 tables are created across migrations. **Current
base tables:**

```text
sources
categories
channels
profiles
settings
paired_devices
auto_sync_agreements
sync_nonces
sync_facts
epg_programmes
watch_history
vod_titles
vod_episodes
vod_favorites
vod_history
vod_hidden
vod_progress
vod_metadata
vod_downloads
vod_locked_categories
recording_schedules
epg_feeds
local_recordings
reminder_fired
trending_snapshots
trending_items
```

### Catalog tables

| Table | Key / relationships | Contents |
|---|---|---|
| `sources` | `id INTEGER PRIMARY KEY AUTOINCREMENT`; unique `(kind,url,username)` where URL not null; optional kind/name/url match in `CatalogWriter`. | `name`, `kind`, `url`, `updated_at_ms`, `import_origin`, `username`, `password`, `user_agent`, `referer`, `prefer_hls`, `catchup_days`, `catchup_prefer_hls`, `server_time_zone`, `give_up_ms`, `sync_live`, `sync_movies`, `sync_series`, `epg_enabled`, `epg_refresh_hours`, `epg_use_logos`, `epg_last_sync_ms`, `epg_status`, `epg_channels`, `epg_programmes`. |
| `categories` | `id`; unique `(source_id,name)`; `source_id REFERENCES sources(id) ON DELETE CASCADE`. | Category name. Blank catalog category `Sem categoria`. |
| `channels` | `(source_id,native_id) WITHOUT ROWID`; `source_id ON DELETE CASCADE`; `category_id REFERENCES categories(id)`. | `name`, `name_search`, `sort_key`, `stream_url`, `logo_url`, `is_radio`, `version_ms`, `version_device`, `deleted`, `catchup`, `catchup_days`, `catchup_source`, `catchup_type`, `catchup_correction_min`, `epg_channel_id`, `direct_source`, `drm_scheme`. `deleted=0` queries verified; no blanket trigger shown. |

Indexes verified: `ix_channels_sort`, `ix_channels_category`, `ix_channels_source`,
`ux_sources_kind_url_account`. VOD / EPG indexes listed per table.

FTS4 search indexes (current `MobileDatabase` Room v57 schema, verified at
Windows commit `e5382fcf1ae105601bf6faf308626d6ef558c7ad`):
`channels_fts`, `movies_fts` and `series_fts` are external-content FTS4
virtual tables (`tokenize=unicode61`, indexed column `name` only, content
tables `channels` / `movies` / `series`), kept in sync by
`room_fts_content_sync_*_fts_*` triggers, with `rowid` equal to the base
table's `id`
(`src/OwnTV.Infrastructure.Storage/Mobile/MobileSchema.Generated.cs`).
`MobileChannelQuery.StreamAsync` matches `channels_fts` via
`c.id IN (SELECT rowid FROM channels_fts WHERE channels_fts MATCH $fts)`
when `FtsQuery.Build` produces an expression, otherwise keeps the
`nameSearch` LIKE fallback — see
[Catalog and Synchronization](Catalog-and-Synchronization#global-channel-search-fts4).
Since W8-3, `MobileVodQuery` global (All-categories) search matches
`movies_fts` / `series_fts` the same way (`t.id IN (SELECT rowid FROM
{movies,series}_fts WHERE ... MATCH $fts)`), with the folded `nameSearch`
LIKE (literal-escaped since W8-4) as fallback — see
[Global VOD search (FTS4) and LIKE escaping](Catalog-and-Synchronization#global-vod-search-fts4-and-like-escaping).
`episodes_fts` also exists in that schema (default tokenizer, no
`unicode61`); W8-1–W8-4 did not modify any FTS table, trigger or the
pre-existing Mobile DAO FTS methods (`Mobile/Daos/{Channel,Movie,Series}Dao.cs`).

### VOD tables

| Table | Keys | Contents |
|---|---|---|
| `vod_titles` | `(source_id,native_id) WITHOUT ROWID`; source FK cascade. | `kind` `0=Movie`,`1=Series`; `name`, `name_search`, `sort_key`, `category_name`, `stream_url`, `poster_url`, `backdrop_url`, `year`, `rating`, `duration_secs`, `plot`, `genres_json`, `added_at_ms`, `provider_name`, `episodes_synced_at`. |
| `vod_episodes` | `(source_id,series_native_id,native_id) WITHOUT ROWID`. | No FK declared; matching rows are written / removed by `SqliteVodWriter`. `season_number`, `episode_number`, `name`, `name_search`, `stream_url`, `still_url`, `plot`, `duration_secs`, `air_date`, `sort_key`. |
| `vod_favorites` | `(profile_id,item_key) WITHOUT ROWID`. | `kind`, `added_at_ms`. Not all per-profile tables have source FK. |
| `vod_history` | `(profile_id,item_key) WITHOUT ROWID`. | `kind`, `watched_at_ms`; ordered recent. |
| `vod_hidden` | `(profile_id,item_key) WITHOUT ROWID`. | Hidden VOD title / episode key. |
| `vod_progress` | `(profile_id,item_key) WITHOUT ROWID`. | `position_ms`, `duration_ms`, `updated_at_ms`. |
| `vod_metadata` | `item_key PRIMARY KEY WITHOUT ROWID`. | `tmdb_id`, `title_art_url`, `backdrop_url`, `overview`, `genres_json`, `cast_json`, `trailer_key`, `rating`, `year`, `fetched_at_ms`, `logo_url`. |
| `vod_downloads` | `id INTEGER PRIMARY KEY AUTOINCREMENT`. | `item_key`, `title`, `url`, `target_path`, `state`, `error`, `bytes_done`, `bytes_total`, `added_at_ms`, `provider`, `speed_bps`, `eta_seconds`, `connections`. |
| `vod_locked_categories` | `category_name PRIMARY KEY WITHOUT ROWID`. | `locked`. |
| `watch_history` | `channel_key PRIMARY KEY WITHOUT ROWID`. | `name`, `category`, `logo_url`, `watched_at_ms`. |
| `SqliteChannelFavoriteStore` uses `sync_facts`. | `(section='Favorites',entity_key)`. | `ChannelFavoriteKeys.Build`, `ChannelFavoriteKeys.Prefix`, JSON `name`, `updated_at_ms`, `device_id`, `deleted`. |

### EPG tables

| Table | Keys | Contents |
|---|---|---|
| `epg_programmes` | `(channel_key,start_ms) WITHOUT ROWID`. | `end_ms`, `title`, `description`, `catchup_url`, `epg_source_id`, `fetched_at_ms`. `epg_source_id=0` legacy / unspecified; positive IDs catalog sources; negative synthetic IDs standalone feeds according `EpgFeed`. |
| `epg_feeds` | `id`; unique `url`. | `name`, `url`, `user_agent`, `last_sync_ms`, `last_error`, `sort_order`, `source_id`. |
| `settings` EPG keys | key/value. | `epg.*` Stalker + source + refresh + match + logo settings; standalone `epg.feed_refresh_hours`; `epg.lastUpdatedMs`. |

Programme query `GuideWindow`, `EpgPriority`, `FeedDedupe`, `SqliteProgrammeQuery`.
Retention in `SqliteEpgStore`: `RetentionMs=7*24*60*60*1000`; `ApplyAsync`
deletes `end_ms < now - retention`; `epg.lastUpdatedMs` updated. No claim older
archive programmes remain after retention. Xtream `ArchiveGuidePlan` can request
historical schedule into currently empty gaps but cannot prevent retention
pruning on subsequent `ApplyAsync`.

### Profiles, settings, sync tables

| Table | Contents / keys |
|---|---|
| `profiles` | `id`, `name`, `is_kids`, `pin_hash`, `is_current`; default `Default`. `ProfileManager`, PIN hash. |
| `settings` | `key PRIMARY KEY WITHOUT ROWID`, `value NOT NULL`. `SqliteGeneralSettings` stores JSON at `general.values`; other stores use keys. |
| `paired_devices` | `device_id`, `name`, `secret`, `address`, `port`, `paired_at_ms`. Local-sync paired peer. |
| `auto_sync_agreements` | `device_id`, `sections`, `local_profile_id`, `their_profile_name`, `gap_ms`, `last_attempt_ms`, `last_success_ms`, `failures`. |
| `sync_nonces` | `nonce`, `received_at_ms`; replay protection. |
| `sync_facts` | `section`, `entity_key`, `json`, `updated_at_ms`, `device_id`, `deleted`. Replicated facts + `EntityVersion`. |
| `sync` device identity | `SqliteDeviceIdentity`, `DeviceId`, `Name`; persistence key/table backing not independently assumed. |

### Recording, reminders, trending tables

| Table | Contents |
|---|---|
| `recording_schedules` | `id`; `channel_key`, `channel_name`, `title`, `start_utc_ms`, `end_utc_ms`, `logo_url`, `created_at_utc_ms`, `capture`, `lead_minutes`. |
| `local_recordings` | `id`; `schedule_id`, `channel_key`, `channel_name`, `title`, `target_path`, `state`, `error`, `start_utc_ms`, `end_utc_ms`, `bytes`, `updated_at_utc_ms`. |
| `reminder_fired` | `schedule_id`, `fired_at_utc_ms`. |
| `trending_snapshots` | `source_id`, `status`, `language`, `refreshed_at_ms`, `candidate_fetched_at_ms`, `next_refresh_at_ms`. |
| `trending_items` | `source_id`, `position`, `kind`, `item_key`, `tmdb_id`, `title`, `year`, `poster_url`, `backdrop_url`, `overview`, `rating`, `trailer_key`, `logo_url`, `trending_rank`. |
| `recording` / `sports` additional files | Sports uses `FileSportsConfigStore`, `FileSportsCacheStore` files under DataRoot; not counted in SQLite table total. |

## Write operations

### `CatalogWriter`

- `EnsureSourceAsync`, `EnsureSourceWithStatusAsync`, `FindXtreamSourceIdAsync`.
- `CatalogSourceDescriptor`; `CatalogSourceWriteResult`; `CatalogChannelDraft`.
- `EnsureSourceAsync` reads existing; updates name / origin / provider fields
  unless `PreserveProviderConfig`; preserves verified unexposed fields in
  tests; `SaveScopeAsync` not reset by re-import. Unique display name.
- `BeginImportAsync`; opens `SqliteConnection`; begins transaction; if
  `replaceExistingChannels`, `DELETE FROM channels WHERE source_id=...`; deletes
  categories; returns `CatalogImportSession`.
- `CatalogImportSession.Add`, `Commit`, `Dispose`; `ResolveCategory`; reused
  insert command; `ON CONFLICT(source_id,native_id) DO UPDATE`; `_seenChannelIds`;
  `_categoryIds`; version timestamp; `_versionMs`.
- `ClearAsync`, `DeleteSourceAsync`. `CatalogWriter.ClearAsync` removes all
  channels, categories, sources in one transaction while retaining settings and
  EPG data; `AppServices.ClearChannelsAsync` additionally calls
  `EpgFeeds.RemoveAllLinkedAsync`, removing source-linked EPG feeds + programmes
  for those feeds while retaining manual / unlinked feeds; it doesn't explicitly
  remove `epg_programmes` for removed catalog sources. `DeleteSourceAsync`
  explicitly removes EPG `epg_source_id=source`, VOD episodes / titles, channels
  / categories, source; per-profile facts / progress / downloads are retained
  according verified `CatalogWriter` comment; `AppServices.DeleteSourceAsync`
  removes EPG feeds, playlist preferences, source test; profile history /
  favorites are not claimed removed.

### `SqliteVodWriter`

- `ReplaceSourceAsync`, `UpsertSourceAsync`, `UpsertTitleSectionAsync`,
  `UpsertEpisodesAsync`, `DeleteEpisodesAsync`, `MarkEpisodesSyncedAsync`,
  `InvalidateEpisodeCachesAsync`, `DeleteSourceAsync`.
- Private `WriteTitlesAsync`, `WriteEpisodesAsync`, `PruneAsync`, and
  `PruneTitleSectionAsync` helpers; temporary `vod_incoming_titles`,
  `vod_incoming_episodes`; transactions.
- Stable `native_id`, `series_native_id`, `VodKey`; `VodEpisodeMerge`;
  `EpisodeOrder`; `AddedAtMs`, `FetchedAtMs`, `episodes_synced_at`.
- `UpsertSourceAsync(prune)`; `UpsertTitleSectionAsync(prune)`;
  `SqliteVodWriter.PruneTitleSectionAsync` catalog-shrink guard on Xtream
  title-section pruning; no claim guard applies to M3U `UpsertSourceAsync`,
  Stalker `UpsertSourceAsync`, or live pruning. Xtream live uses
  `XtreamCatalogImporter.PruneLiveAsync`, which calls
  `XtreamCatalogImporter.ShouldPrune`; M3U uses
  `CatalogWriter.BeginImportAsync` replacement or `UpsertSourceAsync` prune;
  Stalker uses `CatalogWriter.BeginImportAsync` replacement or
  `SqliteVodWriter.UpsertSourceAsync` prune.
- `PruneTitleSectionAsync`: if `existing.Count > 100` and `stale.Length >
  existing.Count * 0.5`, return without pruning; series stale removes matching
  episodes before title. `XtreamCatalogImporter.ShouldPrune`: `stored <= 100 ||
  stale <= stored * 0.5`.

### `SqliteEpgStore`

- `ApplyAsync`; `INSERT ... ON CONFLICT(channel_key,start_ms) DO UPDATE`;
  condition `epg_programmes.fetched_at_ms <= excluded.fetched_at_ms`;
  `epg_source_id`, `fetched_at_ms`; `Programme.CatchupUrl`; `EpgBatch`.
- `LastUpdatedAsync`, `SqliteEpgFeedStore`, `SqliteEpgSettings`, `SqliteSourceRepository`.
- Source `EpgStatus`, `EpgChannels`, `EpgProgrammes`, `EpgLastSyncUtc`.
- Feed `MarkAsync`, `MarkErrorAsync`, `LinkAsync`, `Remove*`, `MergeJsonAsync`,
  `ExportJsonAsync`, `MoveAsync`, `AddAsync`, `UpdateAsync`, `GetAsync`, `ListAsync`.

### Sync / backup persistence

`SqliteSyncPayloadStore.ExportAsync`, `ApplyAsync`; `SyncFacts`; `Fact`;
`EntityVersion`; `BackupPayload`; `BackupSection`; `SectionData`; `AssetFileStore`
for `.own`; `OwnBackupPayloadCodec`; `CoreBackupJson`; `SqliteSyncSettings`;
`SqliteSyncStateStore`; `SqliteDeviceIdentity`. `F2BackupFacts`, `SportsBackupFacts`.
No actual database backup is made implicitly by `MigrateAsync`; no claim a
migration backup copy exists.

## Sensitive fields verified

- `sources.username`, `sources.password`, `sources.user_agent`, `sources.referer`
  and provider URLs can contain user-supplied sensitive material. Xtream
  credentials are passed in request URLs. No application-level encryption is
  applied in inspected `StorageDatabase`, `CatalogWriter`, `SqliteSourceRepository`
  persistence; ordinary SQLite values are read / written. OS disk encryption is
  not asserted. No actual credential values are included here.
- Stalker `EpgSettings` persists `epg.mac`, per-portal `stalker.mac.*`, `epg.token`,
  `epg.signature`, `epg.deviceId`, `epg.deviceId2`, `epg.serialNumber`,
  `epg.login`, `epg.password`, `epg.referer`, `epg.userAgent`, portal URL,
  stream/channel maps. Source rows can also hold username / password for Stalker
  when written by `EnsureStalkerSourceAsync`. No secrets are logged in this Wiki.
- `paired_devices.secret`, sync session secrets, `PairingState.HostingSecret`,
  PIN session are security data; PIN itself is not recorded here. No claim all
  persisted secrets are encrypted at rest.
- `.own` backup encryption is separate from local SQLite encryption.
  `OwnBackupPayloadCodec` supports encrypted container formats verified in code;
  local backup password is not embedded.
- DRM scheme `drm_scheme` contains scheme name only; `DrmPolicy` rejects
  non-`None`; M3U `license_key` and key IDs are not retained.

## Caches and files

See [Cache Management](Cache-Management). `AppPaths`, `AssetFileStore`,
`ChannelLogoCache`, `VodArtwork`, `HeroImageLoader`, `FileSports*`, `AssetPaths`.
Caches do not prove provider stream availability. No private log or real user
database content was read.

## Error handling

- `SqliteException`, `InvalidOperationException`, `ArgumentException`,
  `ArgumentNullException`, `FormatException`, `JsonException`; migration error
  wrapping `InvalidOperationException("Migration {version} ({description}) failed.")`
  with inner `SqliteException`; already-applied replay for verified
  `already exists` / `duplicate column name`.
- `CatalogImportSession.Dispose` rollback; transaction `Commit`; provider-specific
  rollback in Xtream / M3U / Stalker verified separately.
- `App.OnStartup` catches migration exception, logs, shows error, shuts down.
- Source deletion `DELETE` order avoids FK problems; `ForeignKeys=ON`.
- No `SELECT` query shown here uses secret output; no private logs read.

## Cancellation

`CancellationToken` on `OpenAsync`, `MigrateAsync`, `CatalogWriter`,
`CatalogImportSession.Add` internally synchronous but surrounding async caller
cancellation, VOD, EPG, sync, downloads. `CatalogImportSession.Dispose`
rollback on incomplete. On migration cancellation no successful commit; any
partial statements in one transaction are not committed. Not every external
provider side effect can be rolled back.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Room `OwnTVDatabase`; schema version `57`, backup v28 in tag changelog; `SourceEntity`, `ChannelEntity`, `MovieEntity`, `SeriesEntity`, `EpisodeEntity`, `CategoryEntity`, `Epg*`, profiles; `CatalogSyncScheduler`. | Mobile uses Core persistence artifacts; no separate database implementation in shell. | SQLite `owntv.db`; `PRAGMA user_version=20`; 26 tables; `Microsoft.Data.Sqlite`; separate schema history. | Partially verified | No schema conversion attempted; Room v57 != SQLite migration v20; field sets differ; Windows catalog-shrink coverage is provider-specific. | Field-by-field migration only if requested; not infer from version numbers. |

## Known limitations

- No real user's SQLite database was opened. Schema facts are from committed
  migrations; no live `PRAGMA table_info` query was run against app data.
- No database backup/restore compatibility test pre-1.0; repository instructions
  say pre-1.0 data shape may change; after 1.0 migration + backup tests required.
- No rendered UI, provider, or real-device validation. Automated tests passed;
  no test result is inferred beyond actual run recorded in Build and Testing.
- `Sqlite` WAL files, `-shm`, `-wal`, temporary tables, generated `bin` / `obj`
  not documented as committed source.
- Unknown device-identity backing details are not invented; verified reads /
  writes through `SqliteDeviceIdentity`.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  from migrations, SQL, callers, tests; Partially verified for full runtime schema
  introspection.
- [`src/OwnTV.Infrastructure.Storage/StorageDatabase.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/StorageDatabase.cs) — `StorageDatabase`, `OpenAsync`, `MigrateAsync`.
- [`src/OwnTV.Infrastructure.Storage/Migrations.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/Migrations.cs) — `Migration`, `Migrations.All`, versions 1–20, tables / columns.
- [`src/OwnTV.Infrastructure.Storage/CatalogWriter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/CatalogWriter.cs) — source / channel SQL.
- [`src/OwnTV.Infrastructure.Storage/CatalogImportSession.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/CatalogImportSession.cs) — `Add`, `Commit`, `Dispose`, upsert.
- [`src/OwnTV.Infrastructure.Storage/SqliteVodWriter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/SqliteVodWriter.cs) — VOD write / prune.
- [`src/OwnTV.Infrastructure.Storage/SqliteEpgStore.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/SqliteEpgStore.cs) — EPG upsert / retention.
- `SqliteSourceRepository`, `SqliteChannelQuery`, `SqliteVodQuery`, `SqliteProgrammeQuery`, `SqliteEpgFeedStore`, `SqliteEpgSettings`, `SqliteChannelFavoriteStore`, `SqliteSyncPayloadStore`, `SqliteSyncStateStore`, `SqliteRecordingStore`, `SqliteVodDownloadStore`, `SqliteVodLibraryStore`.
- [`src/OwnTV.Desktop.App/AppPaths.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/AppPaths.cs); [`AppDataPaths.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/AppDataPaths.cs).
- `AGENTS.md` project pre-1.0 data policy.
- Relevant tests `CatalogStorageTests`, `CatalogWriterDeleteSourceTests`, `SourceResyncTests`, `SourceScopeTests`, `VodWriterResyncTests`, `VodLibraryLazyEpisodesTests`, `VodDownloadPersistenceTests`, `EpgPersistenceTests`, `EpgSourceTests`, `SyncPersistenceTests`, `SyncStateStoreTests`, `ChannelFavoriteStoreTests`, `CatalogWriterDeleteSourceTests`, `AppDataPathsTests`, `AssetFileStoreTests`.
- **W8 FTS update:** `ruievmonteiro/OwnTV.Windows` @ `e5382fcf1ae105601bf6faf308626d6ef558c7ad` —
  [`src/OwnTV.Infrastructure.Storage/Mobile/MobileSchema.Generated.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Infrastructure.Storage/Mobile/MobileSchema.Generated.cs) (`channels_fts` / `movies_fts` / `series_fts` FTS4 unicode61 + sync triggers; `index_channels_sourceId_remoteId` unique index, `NULL`s distinct);
  [`src/OwnTV.Infrastructure.Storage/MobileChannelQuery.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Infrastructure.Storage/MobileChannelQuery.cs);
  [`src/OwnTV.Infrastructure.Storage/MobileVodQuery.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Infrastructure.Storage/MobileVodQuery.cs);
  [`src/OwnTV.Infrastructure.Storage/CatalogText.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Infrastructure.Storage/CatalogText.cs) (`CatalogText.LikePattern`);
  [`src/OwnTV.Core/FtsQuery.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/e5382fcf1ae105601bf6faf308626d6ef558c7ad/src/OwnTV.Core/FtsQuery.cs).
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/schemas`, `core/src/main/java/tv/own/owntv/core/database`, `CHANGELOG.md`; FTS entities at `core/src/main/java/tv/own/owntv/core/database/entity/FtsEntities.kt` (`ChannelFtsEntity`, `MovieFtsEntity`, `SeriesFtsEntity`, FTS4 unicode61; `EpisodeFtsEntity` default tokenizer).
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `settings.gradle.kts`, `app/build.gradle.kts`, `gradle/libs.versions.toml`.

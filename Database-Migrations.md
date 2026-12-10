# Database Migrations

## Purpose

Document verified forward-only SQLite migration mechanics, current version,
migration inventory, execution, error handling, tests, and limitations at
OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

`Migrations.cs` defines `Migration(int Version, string Description, string Sql)`.
`Migrations.All` is ordered and currently contains versions `1` through `20`;
source comment says “Forward-only schema migrations, tracked with
`PRAGMA user_version`. Never edit a shipped migration: append a new one instead.”
Current inspected highest version is `20`, not OwnTV_Core `core-1.0.72`
Database v57.

## Execution flow

```mermaid
flowchart TD
    Startup[App.OnStartup] --> DB[StorageDatabase]
    DB --> Migrate[StorageDatabase.MigrateAsync]
    Migrate --> Current[Read PRAGMA user_version]
    Current --> Pending[Migrations.All where Version > current ordered ascending]
    Pending --> None{Any pending?}
    None -->|no| Return[Return without commit]
    None -->|yes| Tx[Begin single transaction]
    Tx --> Run[Execute migration.Sql]
    Run --> Stamp[PRAGMA user_version = pending last version]
    Stamp --> Commit[transaction.Commit]
    Run --> Already[IsAlreadyApplied replay path]
    Already --> Split[Split SQL on ';', replay remaining statements]
    Split --> Stamp
    Run --> Fail[InvalidOperationException with version + description]
    Fail --> Rollback[Transaction disposed without commit]
```

- Constructor creates database directory.
- `OpenAsync` applies connection pragmas.
- `current` reads integer `PRAGMA user_version`.
- `pending` `Migrations.All.Where(m => m.Version > current).OrderBy(m => m.Version)`.
- If none, returns.
- Pending migration SQL runs inside one transaction; `PRAGMA user_version` stamp
  uses interpolated integer highest pending version, not user input.
- `IsAlreadyApplied` checks SQLite error code `1` plus `duplicate column name`
  or `already exists`. On full migration `IsAlreadyApplied`, SQL is split on
  semicolons with empty entries removed / trimmed; each statement replays,
  ignoring verified already-applied errors; other errors during replay are not
  ignored. Source comments call this a partially stamped database.
- Ordinary `SqliteException` on migration execution is wrapped in
  `InvalidOperationException` `Migration {version} ({description}) failed.` with
  inner exception; replay errors reached only through already-applied full
  migration path are handled according code.
- `App.OnStartup` catches all exceptions from `MigrateAsync`, logs
  `Falha ao migrar a base de dados`, displays localized `App.DatabaseError`
  with `ex.Message`, `Shutdown(1)`, does not open `MainWindow`.
- `AppLogger` diagnostic output itself does not throw.

## Migration inventory

| Version | Source description |
|---:|---|
| 1 | `catalog: sources, categories, channels, profiles` |
| 2 | `local sync: paired devices, auto-sync agreements, replay nonces` |
| 3 | `local sync: replicated facts per backup section` |
| 4 | `epg: cached programmes with catch-up URLs` |
| 5 | `sources: re-sync origin and category regex filter` |
| 6 | `sources: category filter is global, not per provider` |
| 7 | `shell: local watch history for the Home carousel` |
| 8 | `epg: per-portal sync settings and provenance` |
| 9 | `vod: movies, series, episodes, resume, favourites and downloads` |
| 10 | `filters: include Portuguese VOD categories in the legacy allowlist` |
| 11 | `watching: local programme reminders with no capture service` |
| 12 | `f2: Xtream accounts, standalone EPG feeds, catch-up and network settings` |
| 13 | `f3: DRM scheme declaration without key material` |
| 14 | `f5: download ramp state, capture scheduling and reminder fire log` |
| 15 | `home: TMDB Trending snapshots per IPTV source` |
| 16 | `home: TMDB title logo on Trending items` |
| 17 | `home: TMDB Trending feed rank on items` |
| 18 | `sources: per-section enabled scope` |
| 19 | `epg: link standalone feeds to the playlist that registered them` |
| 20 | `vod: lazy episode cache freshness` |

### Schema history highlights verified

- V1 sources/categories/channels/profiles/settings; channel key `(source_id,native_id)`.
- V4 `epg_programmes`, later provenance `epg_source_id`, `fetched_at_ms`.
- V5 `import_origin`, temporary `category_regex`; V6 removes per-source regex;
  global source filter remains in `settings`.
- V7 `watch_history`.
- V8 per-source EPG configuration / status / counts; `EpgFeeds`.
- V9 VOD titles / episodes / favorites / history / hidden / progress / metadata
  / downloads / locked categories.
- V11 recording schedule; V14 recording scheduling expansion + local recordings
  + reminder log; recording table name `recording_schedules`, not `reminders`.
- V12 Xtream / EPG / catch-up / network columns; `epg_feeds`; source unique
  identity changes from `(kind,url)` to `(kind,url,username)`.
- V13 `channels.drm_scheme`, no key material.
- V15–17 trending snapshots / items + fields.
- V18 `sources.sync_live`, `sync_movies`, `sync_series`.
- V19 `epg_feeds.source_id`.
- V20 `vod_titles.episodes_synced_at`.
- Migration `ALTER TABLE` operations and data backfills in verified SQL are not
  summarized as runtime behavior on a fresh database unless confirmed; read
  individual SQL before relying on upgrade effects.

## Creating a migration

1. Add new `Migration` with next integer version; do not renumber or edit old
   shipped SQL.
2. Keep SQL explicit; prefer `CREATE TABLE IF NOT EXISTS` /
   `CREATE INDEX IF NOT EXISTS` where appropriate, but verify conflict replay.
3. Add schema fields to repository reads/writes, Core model only if contract
   requires, backup/sync conversion if persisted facts require, tests.
4. Validate on empty database and on database at previous `user_version`;
   verify rollback on failure; run full `dotnet build OwnTV.Windows.sln` and
   tests.
5. No project instruction requires pre-1.0 backwards compatibility, but SQL
   `ALTER` / data migration correctness for current format still matters;
   after 1.0 repository policy requires real migration + backup tests.

## Persistence effects

- `SqliteSourceRepository`, `CatalogWriter`, `SqliteVodWriter`, `SqliteEpgStore`,
  settings stores, sync stores query columns introduced by migrations.
- Foreign keys enabled per connection. `CatalogWriter.DeleteSourceAsync` removes
  explicit no-FK rows (`epg_programmes`, `vod_episodes`) and source-linked
  catalog rows; order avoids constraints.
- SQLite `WITHOUT ROWID`, `UNIQUE`, `ON CONFLICT`, `ON DELETE CASCADE` are
  per-table verified; not every FK has cascade.
- Migration itself does not imply backup export compatibility. `OwnBackupPayloadCodec`
  `.own`, `CoreBackupJson`, `F2BackupFacts`, `SyncPayloads` have separate schema
  versions / contracts.
- No automatic file backup was seen before migration in `StorageDatabase`.
  No claim data safety copy exists.

## Error handling

- Migration SQL failure leaves transaction uncommitted; disposal triggers
  rollback where `SqliteTransaction` / connection disposal occurs; no explicit
  `transaction.Rollback()` call in `MigrateAsync`, but no `Commit` occurs.
- `AlreadyApplied` replay can tolerate duplicate columns / existing schema in
  partially stamped databases but can fail on other SQLite errors.
- If a migration fails after some in-transaction statements, single transaction
  design means no `user_version` stamp is committed in verified normal failure.
- `Split(';')` replay in already-applied path is not a full SQL parser; this is
  a source-level limitation, not a recommendation to use semicolons in SQL
  strings / triggers. No such verified shipped trigger was shown.
- Application startup refuses to open catalog window when migration fails.

## Cancellation

`MigrateAsync(CancellationToken ct)`, `OpenAsync`, command execution receive
cancellation. `App.OnStartup` passes no explicit token and uses default.
Cancellation prevents verified successful `Commit`; not every SQLite call has a
fallback conversion; no cancellation success is inferred. `App.OnStartup`
catches `OperationCanceledException` as migration failure and shuts down.

## Tests

Relevant verified tests:

- `OwnTV.Infrastructure.Storage.Tests.TempDatabase` creates temporary SQLite
  databases, applies `MigrateAsync`, disposes.
- Catalog schema tests `CatalogStorageTests`, `CatalogWriterDeleteSourceTests`,
  `SourceResyncTests`, `SourceScopeTests`.
- `EpgPersistenceTests`, `EpgSourceTests`, `EpgFeedSourceLinkTests`.
- `VodDownloadPersistenceTests`, `VodWriterResyncTests`,
  `VodLibraryLazyEpisodesTests`, `VodLibraryPagingTests`, `VodMetadataBatchTests`.
- `SyncPersistenceTests`, `SyncStateStoreTests`, `ChannelFavoriteStoreTests`.
- Migration-adjacent persistence in all Storage tests.
- Full automated suite run result recorded in [Build and Testing](Build-and-Testing.md);
  no separate migration-upgrade matrix test was independently authored for this
  Wiki task.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Room `OwnTVDatabase`; schema v57; `EpgMigration`, `Sync` migrations; `core/schemas`; backup v28. | Core artifacts handle Android migrations; Mobile shell does not duplicate. | SQLite `PRAGMA user_version`; forward-only version 20; separate `.own` schema. | Partially verified | Version numbering and schema cannot be compared numerically; not source-compatible. | No Room→SQLite conversion is claimed; explicit field mapping required. |

## Known limitations

- No real database upgrade was run. No `sqlite3`, rendered app, provider, or
  real user's `owntv.db`; no `PRAGMA table_info` introspection.
- Only committed migration source was read; exact effect on every historical
  database version was not tested.
- No pre-1.0 compatibility requirement is used to claim perfect restoration;
  verified project policy says such compatibility need only be added after 1.0.
- No automatic database backup before migration was verified.
- No `UPDATE` / `ALTER` repair path for all invalid databases was inspected.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  from migration source and callers; Partially verified for historical upgrades.
- [`src/OwnTV.Infrastructure.Storage/Migrations.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/Migrations.cs) — `Migration`, `Migrations.All`, versions 1–20, SQL.
- [`src/OwnTV.Infrastructure.Storage/StorageDatabase.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/StorageDatabase.cs) — `StorageDatabase`, `OpenAsync`, `MigrateAsync`, `IsAlreadyApplied`.
- [`src/OwnTV.Desktop.App/App.xaml.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/App.xaml.cs) — `OnStartup`.
- [`AGENTS.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/AGENTS.md) — project pre-1.0 policy + `Migrations.cs` requirement.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/java/tv/own/owntv/core/database`, `core/schemas`, `EpgMigration`, `CHANGELOG.md`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`.

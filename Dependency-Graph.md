# Dependency Graph

## Purpose

Show verified project references, package references, native dependency, caller
and test relationships at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

Graph edges below come from `ProjectReference`, `PackageReference`, explicit
constructor/caller inspection, `MpvNative`, `native/mpv`, and test project
references. No external service dependency is inferred merely because an API
base URL exists. No edge to OwnTV_Core or OwnTV_Mobile source is present in
Windows `.csproj`; upstream references are documentation/reference checkouts.

## Project references

```mermaid
flowchart TD
    Core[OwnTV.Core]
    Application[OwnTV.Application]
    Backup[OwnTV.Backup.Own]
    Catalog[OwnTV.Infrastructure.Catalog]
    Network[OwnTV.Infrastructure.Network]
    Stalker[OwnTV.Infrastructure.Stalker]
    Storage[OwnTV.Infrastructure.Storage]
    Updates[OwnTV.Infrastructure.Updates]
    Player[OwnTV.Player.Mpv]
    Sync[OwnTV.Sync.Local]
    Desktop[OwnTV.Desktop.App]

    Application --> Core
    Backup --> Core
    Catalog --> Core
    Catalog --> Storage
    Network --> Core
    Stalker --> Core
    Storage --> Core
    Storage --> Backup
    Updates --> Core
    Player --> Core
    Player --> Application
    Sync --> Core
    Sync --> Application

    Desktop --> Core
    Desktop --> Application
    Desktop --> Backup
    Desktop --> Catalog
    Desktop --> Network
    Desktop --> Stalker
    Desktop --> Storage
    Desktop --> Updates
    Desktop --> Player
    Desktop --> Sync
```

### Exact `.csproj` references

| Project | References |
|---|---|
| `OwnTV.Core` | none |
| `OwnTV.Application` | `..\OwnTV.Core\OwnTV.Core.csproj` |
| `OwnTV.Backup.Own` | `..\OwnTV.Core\OwnTV.Core.csproj` |
| `OwnTV.Infrastructure.Storage` | `..\OwnTV.Core\OwnTV.Core.csproj`; `..\OwnTV.Backup.Own\OwnTV.Backup.Own.csproj`; package `Microsoft.Data.Sqlite` `10.0.15` |
| `OwnTV.Infrastructure.Catalog` | `..\OwnTV.Core\OwnTV.Core.csproj`; `..\OwnTV.Infrastructure.Storage\OwnTV.Infrastructure.Storage.csproj` |
| `OwnTV.Infrastructure.Network` | `..\OwnTV.Core\OwnTV.Core.csproj` |
| `OwnTV.Infrastructure.Stalker` | `..\OwnTV.Core\OwnTV.Core.csproj` |
| `OwnTV.Infrastructure.Updates` | `..\OwnTV.Core\OwnTV.Core.csproj` |
| `OwnTV.Player.Mpv` | `..\OwnTV.Core\OwnTV.Core.csproj`; `..\OwnTV.Application\OwnTV.Application.csproj` |
| `OwnTV.Sync.Local` | `..\OwnTV.Core\OwnTV.Core.csproj`; `..\OwnTV.Application\OwnTV.Application.csproj` |
| `OwnTV.Desktop.App` | `..\OwnTV.Core\OwnTV.Core.csproj`; `..\OwnTV.Application\OwnTV.Application.csproj`; `..\OwnTV.Infrastructure.Storage\OwnTV.Infrastructure.Storage.csproj`; `..\OwnTV.Infrastructure.Catalog\OwnTV.Infrastructure.Catalog.csproj`; `..\OwnTV.Infrastructure.Network\OwnTV.Infrastructure.Network.csproj`; `..\OwnTV.Infrastructure.Stalker\OwnTV.Infrastructure.Stalker.csproj`; `..\OwnTV.Infrastructure.Updates\OwnTV.Infrastructure.Updates.csproj`; `..\OwnTV.Backup.Own\OwnTV.Backup.Own.csproj`; `..\OwnTV.Sync.Local\OwnTV.Sync.Local.csproj`; `..\OwnTV.Player.Mpv\OwnTV.Player.Mpv.csproj`; native `native/mpv/x64/mpv-2.dll` copied `PreserveNewest`; brand and font resources; application icon |

## Verified callers

### AppServices callers

`MainWindow`, `SettingsView`, `MoviesView`, `LiveView`, `GuideView`, `SportsView`,
`More*`, `LocalSyncView`, `DownloadsView`, `PlayerView`, `SourceConnectionTester`
callers, `ProtocolProbe`, CLI `App.RunCliAsync`, tests. `App.OnStartup` constructs
`StorageDatabase`, calls `MigrateAsync`, calls `AppServices.CreateAsync`, shows
`MainWindow`, starts `StartSyncAsync`, `RefreshDueEpgSourcesAsync`,
`RefreshDuePlaylistsAsync`, `QueueTrendingRefresh`, `CheckUpdatesOnStartupAsync`.
`App.OnExit` resets locks, disposes `AppServices`, unregisters events.

### Source import callers

- `SettingsView.AddPlaylistAsync` kind `xtream` → `AppServices.ImportXtreamSourceAsync`.
- `SettingsView.AddPlaylistAsync` kind `m3u` → `AppServices.ImportPlaylistAsync`;
  verified provider `get.php` Xtream M3U link can instead call
  `AppServices.ImportXtreamAsync`.
- `SettingsView.AddPlaylistAsync` kind `stalker` → `AppServices.SaveEpgSettingsAsync`,
  then `AppServices.ImportStalkerLibraryAsync`.
- `AppServices.ResyncSourceAsync` called from startup due refresh, manual
  re-sync, `App.RunCliAsync --reimport-stalker`, source editing when resync
  required, M3U / Xtream / Stalker dispatch.
- `AppServices.ImportXtreamAsync`, `ImportXtreamSourceAsync` wrap
  `XtreamCatalogImporter.ImportAsync`; `ImportXtreamSourceAsync` can call
  `XtreamCatalogImporter.SyncRemainderAsync`.
- `AppServices.ImportPlaylistAsync` calls `M3uPlaylistImporter.ImportAllAsync`.
- `AppServices.ImportStalkerLibraryAsync` calls `StalkerCatalogImporter.ImportAsync`,
  `StalkerVodImporter.ImportAsync`, source preference storage; background
  remainder tasks call verified scope imports.
- `AppServices.ImportStalkerChannelsAsync`, `ImportStalkerVodAsync`,
  `ImportM3uVodAsync` are additional verified callers / entry points.

### EPG callers

- `App.OnStartup` → `AppServices.RefreshDueEpgSourcesAsync`.
- `AppServices.RefreshDueEpgSourcesAsync` → `RefreshEpgAsync` per source;
  → `RefreshDueEpgFeedsAsync`; Xtream vs Stalker dispatch in `RefreshEpgAsync`.
- `AppServices.RefreshXtreamEpgAsync` → `XtreamClient.ShortEpgAsync`,
  `XtreamClient.ScheduleAsync`, `CatchupUrl`, `EpgStore.ApplyAsync`.
- `AppServices.RefreshEpgAsync` Stalker branch → `StalkerEpgSource.FetchAsync`,
  → `EpgStore.ApplyAsync`; `ApplyEpgLogosAsync`.
- `GuideView` → `RefreshEpgAsync`, `EpgStore`, `Programmes`.
- `SettingsView` → `RefreshEpgAsync`, `RefreshEpgFeedAsync`, EPG feed CRUD.
- `AppServices.RefreshEpgFeedAsync` → `XmltvEpgSource.FetchAsync`,
  → `EpgStore.ApplyAsync`, `EpgFeeds.MarkAsync`, `MarkErrorAsync`.
- `PlayerView.LoadEpgAsync`, `PlayerView.PlayCatchupAsync`,
  `PlayerView.StepTimeshiftAsync`, `PlayerView.GoLiveAsync`.
- `GuideView.OnWatchCatchup` → `CatchupRequested`; `MainWindow.OnGuideCatchup`
  → `PlayerView.PlayAsync`; `PlayerView` in-player catch-up uses
  `CatchupResolver.Resolve`, not the Guide's precomputed `Programme.CatchupUrl`
  path.

### Playback callers

`MainWindow.OpenChannelAsync`, `MainWindow.OpenVodPlaybackAsync`,
`MainWindow.PlayVodTileAsync`, `GuideView`, `LiveView`, `SportsView`, Home
callers; `PlayerView.PlayAsync`, `PlayVodAsync`, `PlayCoreAsync`,
`StartPlaybackAsync`, `StartPlaybackCoreAsync`, `TryStartPlayback`,
`ReconnectAsync`, `PlayCatchupAsync`, `AutoReloadAsync`. `PlayerView` uses
`MpvPlayer`, `MpvHost`, `ResolvedPlayback`, `PlaybackRequest`, `PlayerSettings`,
`VodPlaybackSnapshot`, `TheIntroDbClient`, `PlaybackState`. `VodPlaybackUrlResolver`
and `StalkerPlaybackUrlResolver`, `VodLibrary`, `VodDownload` are called in
verified VOD / Stalker paths.

### Sync callers

`App.OnStartup` → `AppServices.StartSyncAsync`; `LocalSyncView`, `MoreLeafView`,
`SyncDevicesWindow`, `PairDeviceWindow`; `AppServices.PairAsync`, `BeginPairing`,
`EndPairing`, `PreviewSyncAsync`, `PreviewBackupAsync`, `ExportBackupAsync`,
`ImportBackupAsync`, `SetAutoSyncAsync`, `StartSyncAsync`;
`Sync.StopBackgroundAsync` called in `AppServices.DisposeAsync`;
`SyncCoordinator`, `SyncEndpointHandler`, `MergeEngine`,
`OwnBackupPayloadCodec`, `AssetFileStore`, `SqliteSyncPayloadStore`.
Provider re-sync and local sync are distinct.

## Native and external dependencies

- `OwnTV.Desktop.App` includes `native/mpv/x64/mpv-2.dll`, linked output name
  `mpv-2.dll`, `CopyToOutputDirectory=PreserveNewest`.
- `OwnTV.Player.Mpv` P/Invokes `MpvLibrary.DllName="mpv-2"`; no second engine.
- `native/mpv/README.md` pinned libmpv build + SHA256 + source provider;
  `native/mpv/THIRD_PARTY_NOTICES.md`, `THIRD_PARTY_NOTICES.md` attribution.
- Native Windows APIs `user32.dll`, window creation, dispatcher, HWND; Windows
  Forms `Screen`, WPF `HwndHost`, `BitmapImage`, `RenderTargetBitmap`; no WinRT.
- Runtime user-supplied provider HTTP(S), Xtream server, Stalker portal, XMLTV,
  TMDB / provider metadata, ESPN, TheIntroDB, GitHub Releases; current update
  distribution disabled.
- `OwnTV.Core` has no runtime network or database.

## Test graph

```mermaid
flowchart TD
    CoreTests[OwnTV.Core.Tests] --> Core[OwnTV.Core]
    CoreTests --> Catalog[OwnTV.Infrastructure.Catalog]
    StorageTests[OwnTV.Infrastructure.Storage.Tests] --> Core
    StorageTests --> Storage[OwnTV.Infrastructure.Storage]
    StorageTests --> Catalog
    StorageTests --> Application[OwnTV.Application]
    StalkerTests[OwnTV.Infrastructure.Stalker.Tests] --> Core
    StalkerTests --> Stalker[OwnTV.Infrastructure.Stalker]
    BackupTests[OwnTV.Backup.Own.Tests] --> Core
    BackupTests --> Backup[OwnTV.Backup.Own]
    SyncTests[OwnTV.Sync.Local.Tests] --> Core
    SyncTests --> Backup
    SyncTests --> Sync[OwnTV.Sync.Local]
    PlayerTests[OwnTV.Player.Mpv.Tests] --> Player[OwnTV.Player.Mpv]
    UpdateTests[OwnTV.Infrastructure.Updates.Tests] --> Core
    UpdateTests --> Updates[OwnTV.Infrastructure.Updates]
```

## Error handling

No cycle is introduced by documenting these links. Build with warnings as errors.
Migration failure stops app startup. Provider failures follow
[Known Limitations](Known-Limitations.md); diagnostic redaction `NetworkRedaction`
exists but does not mean every provider error is guaranteed secret-free.

## Upstream comparison

| Upstream Core | Upstream Mobile | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| `core`, `player-core`; Koin; Android WorkManager; Room; Gradle. | `app`, `baselineprofile`; Koin; AndroidX; Compose; Gradle; Core `1.0.72`. | Solution projects above; manual DI; SQLite; WPF; libmpv; MSBuild. | Verified | No source-compatible dependency match; Windows does not inject OwnTV_Core artifacts. | Refresh graph when project files change. |

## Known limitations

- Explicit caller inspection was feature-oriented, not a whole-repository
  call-graph analysis; “Verified callers” lists callers actually inspected,
  not a proof no other callers exist.
- No `dotnet` dependency graph rendering tool, Mermaid renderer, package
  vulnerability audit, clean restore, or upstream build was run for this task;
  repository `dotnet build` and `dotnet test` were run.
- No credentials, private URLs, local secret files, or generated `obj` / `bin`
  contents were inspected.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  from `.csproj`, called source, tests; Partially verified for complete caller
  closure.
- All project files named in tables, inspected at commit; `OwnTV.Windows.sln`.
- `src/OwnTV.Desktop.App/App.xaml.cs`, `AppServices.cs`, `Views/*`, `StalkerPlaybackUrlResolver.cs`, `VodPlaybackUrlResolver.cs`, `SourceConnectionTester.cs`, `ProtocolProbe.cs`.
- `src/OwnTV.Infrastructure.Catalog/*`, `src/OwnTV.Infrastructure.Stalker/*`, `src/OwnTV.Infrastructure.Storage/*`, `src/OwnTV.Player.Mpv/*`, `src/OwnTV.Sync.Local/*`, `src/OwnTV.Backup.Own/*`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `build.gradle.kts`, `core`, `player-core`, `settings.gradle.kts`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`, `build.gradle.kts`.

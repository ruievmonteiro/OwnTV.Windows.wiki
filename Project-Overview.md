# Project Overview

## Purpose

Document the actual OwnTV.Windows implementation at version `0.3.3`, commit
`218de57d3ce244249932bf09d3dd0048e02dea30`. The Wiki distinguishes verified
Windows behavior from upstream OwnTV_Core and OwnTV_Mobile reference behavior;
it does not describe upstream projects as being maintained by OwnTV.Windows.

## Overview

OwnTV.Windows is a native Windows client. The repository `README.md` calls it a
“Native Windows client for OwnTV” using WPF + `libmpv` + Local Sync. It says
the project reimplements the OwnTV mobile experience, targets porting the Android
application from OwnTV_Mobile, and is not officially connected to the original
OwnTV application or its developers. Its stated current focus is visual parity
on Home and remaining menus, with some functionality still not fully implemented.
It identifies OwnTV_Mobile as reference UI and feature parity, OwnTV_Core as
headless engine and canonical data contracts, and says Windows reimplements
those contracts in C#/WPF.

At source level, `OwnTV.Desktop.App` is a `WinExe`; `UseWPF` and
`UseWindowsForms` are enabled. `App.OnStartup` creates `AppPaths.DataRoot`, opens
`StorageDatabase` at `AppPaths.DatabasePath`, awaits `StorageDatabase.MigrateAsync`,
creates `AppServices`, shows `MainWindow`, starts local sync, checks due EPG and
playlist refreshes, queues trending refresh, and checks updates when enabled.
Migration failure logs, displays an error, shuts down with code `1`, and prevents
the window from opening.

## Implementation

### Verified source kinds and features

- `m3u`, `xtream`, and `stalker` source kinds.
- M3U/M3U8 local or HTTP(S) playlists; verified M3U VOD/series classification;
  optional XMLTV guide feeds; M3U catch-up tags.
- Xtream Live TV, Movies, Series; per-section `SyncScopeChoice.Now`, `Later`,
  `Off`; `SyncRemainderAsync`; provider settings; EPG; catch-up.
- Stalker Live TV, Movies, Series; MAC device authentication; optional login,
  password, serial number, device IDs, signature; EPG; catch-up; streamed
  `create_link` resolution.
- SQLite catalog, per-profile favorites/history/progress, VOD downloads,
  recordings/reminders, local sync, `.own` backup/restore, TMDB/provider metadata,
  Sports, updates, profiles, category filtering, localization. These are
  implementation surfaces, not a claim that every path was exhaustively tested.
- Single libmpv playback path, optional external player handoff, EPG grid, VOD
  playback, resume, catch-up. In-app DRM-declared streams are explicitly refused
  rather than played unprotected; verified external-player ordering discrepancy
  is documented in [Playback and EPG](Playback-and-EPG.md).

### Project scope exclusions verified in inspected source

- No second in-app media engine is configured; `PlaybackCapabilities.SupportsDrm`
  is `false`; `DrmPolicy.IsUnsupported` rejects every scheme other than `None`.
- No DRM key material is retained; `DrmPolicy` documents refusal to play
  protected streams and `M3uPlaylistParser` discards `license_key` / key IDs.
- No upstream source file is vendored by OwnTV.Windows according to
  `THIRD_PARTY_NOTICES.md`; independent C# reimplementations are explicitly
  distinguished from GPL-3 upstream code.
- No application-source changes are part of this Wiki task.

## Execution flow

```mermaid
flowchart TD
    Start[App.OnStartup] --> Data[Create data directory]
    Data --> DB[StorageDatabase.MigrateAsync]
    DB --> Services[AppServices.CreateAsync]
    Services --> Window[MainWindow.Show]
    Services --> Sync[AppServices.StartSyncAsync]
    Services --> Epg[RefreshDueEpgSourcesAsync]
    Services --> Playlists[RefreshDuePlaylistsAsync]
    Services --> Trending[QueueTrendingRefresh]
    Services --> Updates[CheckUpdatesOnStartupAsync]
    Window --> Source[SettingsView source import]
    Source --> Service[AppServices imports]
    Service --> Catalog[CatalogWriter / SqliteVodWriter]
    Catalog --> SQLite[(SQLite owntv.db)]
    Window --> Play[PlayerView.PlayAsync / PlayVodAsync]
    Play --> Resolve[IPlaybackUrlResolver / IVodPlaybackResolver]
    Resolve --> Mpv[MpvPlayer.OpenAsync]
```

## Dependencies

- .NET SDK `10.0.400`, `rollForward=latestFeature`; WPF; Windows Forms; Windows
  targeting; `net10.0-windows`; `net10.0`.
- `Microsoft.Data.Sqlite` `10.0.15`; no ORM.
- `mpv-2.dll`, libmpv through P/Invoke; `MpvHost` supplies an `HWND`; pinned
  native build details are in `native/mpv/README.md`.
- `OwnTV.Core`, `OwnTV.Application`, `OwnTV.Infrastructure.Catalog`,
  `OwnTV.Infrastructure.Storage`, `OwnTV.Infrastructure.Network`,
  `OwnTV.Infrastructure.Stalker`, `OwnTV.Infrastructure.Updates`,
  `OwnTV.Backup.Own`, `OwnTV.Sync.Local`, `OwnTV.Player.Mpv`.
- Test projects use `xunit.v3` `4.0.3`; runner is Microsoft.Testing.Platform.

## Error handling

- Global `DispatcherUnhandledException`, `AppDomain.CurrentDomain.UnhandledException`,
  `TaskScheduler.UnobservedTaskException`, and CLI per-source errors are logged;
  dispatcher exceptions are marked handled after an error dialog.
- `AppLogger` appends bounded diagnostic output; diagnostic failure must not break
  application operation. Sensitive-output restrictions in documentation are
  separate from runtime provider credentials stored by source settings.
- Source imports have provider-specific rollback/cleanup, transaction rollback,
  warnings, cancellation, and `AppServices` / `SettingsView` error reporting.
- Playback errors are mapped by `PlayerView.LocalizePlaybackError`; failed starts
  are shown and logged; in-app DRM refusal never falls back to unprotected
  playback; verified external-player ordering discrepancy is separate.
- See [Application Architecture](Application-Architecture.md),
  [Catalog and Synchronization](Catalog-and-Synchronization.md), and
  [Known Limitations](Known-Limitations.md).

## Upstream comparison

| Area | Upstream Core | Upstream Mobile | Windows implementation | Verification status | Known differences | Remaining work |
|---|---|---|---|---|---|---|
| Port objective | Core `core-1.0.72` is canonical business logic and data contracts. | Mobile is reference UI and feature parity at verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`; pins `owntvCore=1.0.72`. | C#/WPF reimplementation, not full parity claimed. | Partially verified | Feature coverage and platform differences remain; see matrix. | Complete feature-by-feature and real-provider validation; no exhaustive parity proof. |
| Version identity | Tag `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`. | No OwnTV.Windows-pinned Mobile SHA found; actual checkout verified. | Windows `0.3.3`, commit `218de57d3ce244249932bf09d3dd0048e02dea30`. | Verified | Independent version numbering. | Keep commit references updated when inspecting a later checkout. |

## Known limitations

- “Current focus” and milestone notes in repository documentation are not proof
  that every feature has complete parity or live-provider validation.
- `HeroVersions` is rendered when Home trending is enabled, but source comments
  and `ToDo.md` state that its click action and version data are not implemented.
- No automated test in this task exercised a real external provider, real device,
  installed Windows package, or rendered WPF session; see
  [Build and Testing](Build-and-Testing.md).
- No OwnTV.Windows root `LICENSE` was present at the inspected commit; do not
  infer its license from upstream GPL-3 references. See
  [GPL-3 Attribution](GPL-3-Attribution.md).

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified.
- [`README.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/README.md) — `OwnTV.Windows`, port status, references, build/run.
- [`Directory.Build.props`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/Directory.Build.props) — `Version`, `TargetFramework`, compiler settings.
- [`global.json`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/global.json) — SDK `10.0.400`, `rollForward`, test runner.
- [`src/OwnTV.Desktop.App/OwnTV.Desktop.App.csproj`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/OwnTV.Desktop.App.csproj) — `OutputType`, `TargetFramework`, WPF/Windows Forms, references, `mpv-2.dll`.
- [`src/OwnTV.Desktop.App/App.xaml.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/App.xaml.cs) — `OnStartup`, `OnExit`, exception handlers, `RunCliAsync`.
- [`src/OwnTV.Desktop.App/AppServices.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/AppServices.cs) — `CreateAsync`, `InitializeAsync`, imports, EPG, playback, sync, disposal.
- [`src/OwnTV.Core/Domain/Domain.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/Domain/Domain.cs) — `Source`, `Channel`, `Programme`, `Profile`.
- [`src/OwnTV.Core/Playback/DrmPolicy.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/Playback/DrmPolicy.cs) — `DrmScheme`, `DrmPolicy.IsUnsupported`, `UnsupportedErrorCode`.
- [`THIRD_PARTY_NOTICES.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/THIRD_PARTY_NOTICES.md) — third-party attribution and independent reimplementations.
- [`ToDo.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/ToDo.md) — `HeroVersions` remaining work.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`; `CHANGELOG.md`, `LICENSE`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`; `README.md`, `build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`.

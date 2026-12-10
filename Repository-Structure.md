# Repository Structure

## Purpose

Map verified repository contents at OwnTV.Windows commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

Root repository name from Git remote: `OwnTV.Windows`; canonical remote:
`https://github.com/ruievmonteiro/OwnTV.Windows.git`. Solution:
`OwnTV.Windows.sln`. No `LICENSE`, `COPYING`, project-root `CHANGELOG`, or ADR
directory was found at inspected commit. `.gitignore`, `.gitattributes`,
`Directory.Build.props`, `global.json`, `README.md`, `THIRD_PARTY_NOTICES.md`,
`ToDo.md`, `AGENTS.md`, `dev-readme.md`, `OwnTV.Desktop.App.exe.lnk`, `artifacts`,
`docs`, `mockups`, `native`, `scripts`, `src`, `tests`, `.github`, `.opencode`
are repository-root entries. The root shortcut is untracked working-copy content,
not a committed repository file.

## Source projects

| Project | Target / output | Verified responsibility | Project references / package |
|---|---|---|---|
| `src/OwnTV.Core` | `net10.0` class library | Domain models, ports, pure rules, downloads, F2 Xtream/EPG/catch-up, playback policy, recordings, reminders, Sports, sync contracts, update version; no I/O or UI | none in project file |
| `src/OwnTV.Application` | `net10.0` class library | Profiles, kids filtering, playback support, TheIntroDB, recording, Sports, trending, VOD library/download/home services, observables, sync contracts | `OwnTV.Core` |
| `src/OwnTV.Infrastructure.Storage` | `net10.0` class library | SQLite `StorageDatabase`, migrations, repositories, queries, writers, EPG, VOD, profiles, settings, local-sync persistence, recordings, downloads, sports stores, caches, `.own` asset file store | `Microsoft.Data.Sqlite` `10.0.15`; `OwnTV.Core`; `OwnTV.Backup.Own` |
| `src/OwnTV.Infrastructure.Catalog` | `net10.0` class library | M3U parser/importer/VOD, Xtream client/importer, Stalker catalog wrapper, XMLTV, TMDB, ESPN, source repair/merge, legacy source merge | `OwnTV.Core`; `OwnTV.Infrastructure.Storage` |
| `src/OwnTV.Infrastructure.Network` | `net10.0` class library | `NetworkClientFactory`, custom DNS wire/resolver, bounded DNS, MPV network options | `OwnTV.Core` |
| `src/OwnTV.Infrastructure.Stalker` | `net10.0` class library | Stalker URIs, portal client, auth/profile/handshake, live channels, VOD, EPG, art, stream resolution, parsers, source unification helpers are partly in Catalog | `OwnTV.Core` |
| `src/OwnTV.Infrastructure.Updates` | `net10.0` class library | GitHub Releases source, update downloading, update support; current distribution disabled by `AppServices.UpdateDistribution.UpdatesEnabled=false` | `OwnTV.Core` |
| `src/OwnTV.Backup.Own` | `net10.0` class library | `.own` container codec, encryption, assets, Core backup JSON translation, format constants, asset paths | `OwnTV.Core` |
| `src/OwnTV.Sync.Local` | `net10.0` class library | Discovery, pairing, signing, HTTP transports, local server/endpoint, protocol, merge, sync coordinator, backup interoperability | `OwnTV.Core`; `OwnTV.Application` |
| `src/OwnTV.Player.Mpv` | `net10.0` class library | `MpvPlayer`, `MpvStartLadder`, stream info, playback errors, observables; P/Invoke `MpvNative`, `MpvHandle`, `MpvLibrary`; no second engine | `OwnTV.Core`; `OwnTV.Application` |
| `src/OwnTV.Desktop.App` | `net10.0-windows`, `WinExe` | WPF + Windows Forms shell; `App`, `AppServices`, `MainWindow`, views, dialogs, themes, localization, native interop, `MpvHost`, providers' playback resolvers, protocol probe, synthetic playlist, logging/paths, CLI; copies `mpv-2.dll`; brand/font resources; application icon | projects listed in `OwnTV.Desktop.App.csproj`: Core, Application, Storage, Catalog, Network, Stalker, Updates, Backup, Sync, Player |

## Tests

Seven test projects are in solution and on disk:

1. `tests/OwnTV.Core.Tests` — domain, parser, contract, policy tests; references
   Core + Catalog and links `AppLanguages.cs`.
2. `tests/OwnTV.Infrastructure.Storage.Tests` — SQLite, importers, VOD, EPG,
   sync persistence, recordings, downloads, profiles, filters, migrations-adjacent
   persistence; references Core, Storage, Catalog, Application; Sports fixtures.
3. `tests/OwnTV.Infrastructure.Stalker.Tests` — Stalker client/source/VOD/EPG;
   references Core + Stalker.
4. `tests/OwnTV.Infrastructure.Updates.Tests` — update source/version/download;
   references Core + Updates.
5. `tests/OwnTV.Backup.Own.Tests` — `.own`, Core backup JSON, interoperability;
   references Core + Backup.
6. `tests/OwnTV.Sync.Local.Tests` — protocol, signing, merge, discovery,
   pairing, transport, sync integration, fixtures; references Core + Backup +
   Sync.
7. `tests/OwnTV.Player.Mpv.Tests` — DRM, start ladder, playback error/info,
   speed, subtitles, TheIntroDB, playback matrix; references Player.

Tests use xUnit v3 `4.0.3`, `OutputType=Exe`, Microsoft.Testing.Platform.
Solution test projects use test names such as `XtreamCatalogImporterTests`,
`XtreamClientTests`, `M3uPhase3Tests`, `M3uVodTests`, `M3uPlaylistParserTests`,
`StalkerCatalogImporterTests`, `StalkerPortalSourceTests`, `StalkerEpgTests`,
`StalkerVodTests`, `EpgPersistenceTests`, `EpgSourceTests`, `CatalogStorageTests`,
`SourceResyncTests`, `SourceScopeTests`, `VodWriterResyncTests`,
`PlaylistEditAndPruneTests`, `MpvStartLadderTests`, `DrmPolicyTests`,
`F8PlaybackMatrixTests`, `LiveReconnectPolicyTests`.

## Non-code directories

| Path | Verified contents |
|---|---|
| `native` | `native/mpv/README.md`, `native/mpv/THIRD_PARTY_NOTICES.md`, `native/mpv/x64/.gitkeep`, `native/mpv/x64/mpv-2.dll` may exist locally; DLL is Git-ignored, not committed; pinned release + hashes in `native/mpv/README.md`. Solution `native` folder. |
| `docs/design` | `ui-style-guide.md`, `action-sheet-style.md`. No ADR collection. |
| `scripts` | `publish-portable.ps1`; verified portable publishing, hash check, `portable.txt`, ZIP output. |
| `.github` | `FUNDING.yml`; workflows in upstream references are separate OwnTV_Mobile checkout; OwnTV.Windows repository `.github` at inspected commit contains funding only in root listing. |
| `mockups` | SVG/PNG visual references; not runtime proof. |
| `artifacts` | Build/package output directory; not source evidence. |
| `TestResults` | Test output directory; not documentation evidence; contents not used. |
| `docs` | Design docs only at inspected commit. |
| `.opencode` | Agent/skill/commands for this Wiki work; not application runtime. |

## Shared build configuration

`Directory.Build.props`: target `net10.0`, `EnableWindowsTargeting`, nullable,
implicit usings, latest C#, `TreatWarningsAsErrors`, `EnforceCodeStyleInBuild`,
`GenerateDocumentationFile=false`, Company/Product `OwnTV.Windows`, `Version=0.3.3`.
`global.json`: SDK `10.0.400`, `rollForward=latestFeature`, test runner
Microsoft.Testing.Platform. `native/mpv` DLL supply procedure is in
`native/mpv/README.md`. Publishing is in `scripts/publish-portable.ps1`.

## Dependencies

Full verified project references are in [Dependency Graph](Dependency-Graph.md).
Production package reference verified in project files: `Microsoft.Data.Sqlite`.
Test package reference verified: `xunit.v3`. Other native code dependencies in
`THIRD_PARTY_NOTICES.md` are attributed separately, including libmpv and pinned
mpv-winbuild; no project dependency files are modified.

## Error handling

Repository structure itself has no runtime error paths. Build-time warnings are
errors; migration/build instructions require explicit native DLL presence for
portable packaging. Missing source files are not documented as implemented.
No external checkouts are located inside repository; upstream references are
inspected in separate verified checkouts.

## Upstream comparison

| Upstream Core | Upstream Mobile | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Kotlin `core`, `player-core`, tests, schemas, tools; Android Core repo; GPL-3; version `core-1.0.72`. | Kotlin/Compose `app`, `baselineprofile`, tests; `settings.gradle.kts`; `app/build.gradle.kts`; GPL-3; Core `1.0.72`. | C# WPF solution; SQLite; WPF views; separate native mpv; version `0.3.3`. | Verified | Completely different repository/platform layout; not source-compatible. | Do not mix source trees; inspect upstream separately. |

## Known limitations

- `.github` content at OwnTV.Windows root listing is not assumed to include
  workflows; verified only `FUNDING.yml`.
- `StalkerSources`, `M3uSources`, `LegacySourceMerge` repair logic lives in
  Catalog; exact class names are preserved but not all implementation read
  exhaustively.
- Root `.gitignore` contents were not treated as runtime evidence; `git check-ignore`
  verified `native/mpv/x64/*.dll`.
- No root `LICENSE`, project `CHANGELOG`, or ADR directory in OwnTV.Windows.
  Wiki output initially had placeholder `Home.md`; incomplete partial pages +
  `_Sidebar` from a failed agent were inspected, corrected, completed, and
  verified. Required initial Wiki pages now exist; no ADRs created.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`, tag
  `0.3.3`; **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`;
  **verification:** Verified from `git ls-tree`, `git ls-files`, source, tests,
  and project files.
- [`OwnTV.Windows.sln`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/OwnTV.Windows.sln)
- [`Directory.Build.props`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/Directory.Build.props)
- [`global.json`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/global.json)
- [`THIRD_PARTY_NOTICES.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/THIRD_PARTY_NOTICES.md)
- [`native/mpv/README.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/native/mpv/README.md)
- [`scripts/publish-portable.ps1`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/scripts/publish-portable.ps1)
- Project files under [`src`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/src) pinned to commit; `OwnTV.Core.csproj`, `OwnTV.Application.csproj`, `OwnTV.Infrastructure.*`, `OwnTV.Backup.Own`, `OwnTV.Sync.Local`, `OwnTV.Player.Mpv`, `OwnTV.Desktop.App`.
- Test projects under [`tests`](https://github.com/ruievmonteiro/OwnTV.Windows/tree/218de57d3ce244249932bf09d3dd0048e02dea30/tests) pinned to commit.
- **Upstream Core:** `ahXN00/OwnTV_Core`, tag `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`.

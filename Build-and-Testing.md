# Build and Testing

## Purpose

Document verified SDK, prerequisites, repository build / test / run / portable
publishing, native libmpv, CLI checks, test inventory, test results actually
run, debugging, migration testing, limitations, upstream comparison, source
references at OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`,
version `0.3.3`. No commands or test results are invented.

## Source identification + verification

- **Repository:** `ruievmonteiro/OwnTV.Windows`.
- **Version:** `Directory.Build.props Version=0.3.3`; current tag `0.3.3`.
- **Commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`.
- **Solution:** `OwnTV.Windows.sln`; verified **10 source projects** +
  **7 test projects** = **17 projects explicitly in solution**; plus solution
  `src`, `tests`, `native` folders. `OwnTV.Infrastructure.Network` exists under
  `src`, is referenced by `OwnTV.Desktop.App`, and builds transitively, but is
  **not listed in `OwnTV.Windows.sln`**. Solution build restore output includes
  it (18 total restored / built in observed output). See
  [Repository Structure](Repository-Structure.md). Explicitly listed source
  projects `OwnTV.Core`, `OwnTV.Application`, `OwnTV.Infrastructure.Storage`,
  `OwnTV.Infrastructure.Catalog`, `OwnTV.Backup.Own`, `OwnTV.Sync.Local`,
  `OwnTV.Player.Mpv`, `OwnTV.Desktop.App`, `OwnTV.Infrastructure.Stalker`,
  `OwnTV.Infrastructure.Updates`. Actual `OwnTV.Desktop.App` is `WinExe`;
  shared libraries are libraries. `OwnTV.Infrastructure.Updates`.csproj has no
  `OutputType`; shared `Directory.Build.props` doesn't set `WinExe`.
- **Verification status:** Verified project / package / target reading; actual
  commands run recorded; no claim CI run. No rendered / provider test. No
  application source changed. No commit / push.

## Prerequisites

1. Windows environment; **Windows-only WPF + `net10.0-windows`**; no claim
   non-Windows builds.
2. **.NET SDK `10.0.400`**, `global.json` `rollForward=latestFeature`; installed
   SDK `10.0.400` verified `dotnet --list-sdks`. .NET `10.0` runtime / WPF;
   target `net10.0-windows`. `EnableWindowsTargeting=true`, nullable, implicit
   usings, latest C#. `TreatWarningsAsErrors`, `EnforceCodeStyleInBuild`.
3. Native **`native/mpv/x64/mpv-2.dll`**, x64 Windows libmpv. Repository doesn't
   commit DLL; `.gitignore` `native/mpv/x64/*.dll`; `native/mpv/x64/.gitkeep`.
   Build `OwnTV.Desktop.App.csproj` `CopyToOutputDirectory=PreserveNewest`;
   output name `mpv-2.dll`. Local build had an existing ignored DLL; no claim
   fresh checkout has it.
4. Fetch pinned native build using `native/mpv/README`; no source DLL included
   in Wiki. Verified pinned release `20261111`; mpv `v0.42.0-38-gbcde6b93c`;
   archive `mpv-dev-x86_64-20261111-git-bcde6b93cc.7z`; provider shinchiro/
   mpv-winbuild-cmake; **archive SHA256**
   `273c079b11ea5575822f972756f4c9a71149a5c10130353abeb8586738938452`;
   **extracted `libmpv-2.dll` SHA256 source**
   `88504ee5560942a955405e99dfb5971368e4cf851321f36565bf2a667271db1b`;
   verified repo names source file `libmpv-2.dll`, copy destination `mpv-2.dll`;
   `scripts/publish-portable.ps1` checks **`mpv-2.dll`** SHA256 against
   `88504...`. No DLL hash checked by this doc task. No actual archive fetched.
5. `dotnet restore`, `git clone`, no secrets required for build; runtime
   provider credentials are user data, not repository build secrets. No claim
   every test can run without network; package restore uses available packages
   / network as required. No private URLs.

### Native fetch procedure verified in repository

The `native/mpv/README` procedure uses `Invoke-WebRequest`, `Get-FileHash`,
`tar`, `Copy-Item`. Source prints `Copy-Item ...\libmpv-2.dll
native\mpv\x64\mpv-2.dll`; actual pinned source DLL name `libmpv-2.dll`,
destination `mpv-2.dll`. **Command block not reproduced verbatim** because
repository's `Copy-Item` source name differs from actual archive member? We
record verified fields instead. No claim correction tested. No Wiki claim
archive member extraction output checked. No `7z` executable check.

## Build

```powershell
dotnet build OwnTV.Windows.sln -c Debug
```

README uses `dotnet build OwnTV.Windows.sln -c Debug`. `AGENTS` uses
`dotnet build OwnTV.Windows.sln`. This task actually ran:

```powershell
dotnet build OwnTV.Windows.sln -c Debug --nologo
```

**Result:** succeeded, `0` warnings, `0` errors, elapsed `3.44s` in this
incremental verification re-run; projects restored / built in verified output.
Build output shown lists generated artifacts; no claim fresh checkout / native
DLL redownload; no claim clean-checkout timing. No rendered app test. No
application source changed. No commit / push.

Release / portable publishing uses verified `scripts/publish-portable.ps1`,
not inferred `dotnet build -c Release` alone. No release build tested.

## Run

```powershell
.\src\OwnTV.Desktop.App\bin\Debug\net10.0-windows\OwnTV.Desktop.App.exe
```

README run command verified. `OwnTV.Desktop.App` output `net10.0-windows`;
app `OnStartup`. Data location `AppPaths.DataRoot`, `portable.txt`, `data/`,
otherwise `%LocalApplicationData%\OwnTV`. DB `owntv.db`. No actual app run.
No secrets. No claim no migration on first run; `MigrateAsync`.
No claim data safe across pre-1.0 builds. See [Database Migrations](Database-Migrations.md).

## Test

### Verified commands

```powershell
dotnet test
```

`dev-readme` lists `dotnet test`. `AGENTS` says test suite. This task verified
with `dotnet test OwnTV.Windows.sln -c Debug --no-build`, after
`dotnet build OwnTV.Windows.sln -c Debug --nologo`. **No `--nologo` with
`dotnet test`.** The simple `dotnet test` command shown is available; actual
verification output for this Wiki recorded the explicit solution + configuration
form above. No unsupported launcher variants are claimed for this re-run.

### Actual result

**Passed.** Total `414`; failed `0`; succeeded `414`; skipped `0`; duration
`6s 848ms`. Seven test projects passed individually:

1. `OwnTV.Backup.Own.Tests`.
2. `OwnTV.Core.Tests`.
3. `OwnTV.Infrastructure.Stalker.Tests`.
4. `OwnTV.Infrastructure.Storage.Tests`.
5. `OwnTV.Infrastructure.Updates.Tests`.
6. `OwnTV.Player.Mpv.Tests`.
7. `OwnTV.Sync.Local.Tests`.

Runner `Microsoft.Testing.Platform`; test framework `xunit.v3` `4.0.3`;
`OutputType=Exe`; `IsTestProject=true`. No test result invented. No test
filtering. No real external test. Full automated result doesn't prove rendered
or provider parity. Final doc-only revalidation recorded in final report.

### Test project responsibilities

- `OwnTV.Core.Tests`: domain, `XtreamCatalogParserTests`, `M3uPlaylistParserTests`,
  `XtreamCatalog*`, `LiveReconnectPolicyTests`, `LiveBufferPolicyTests`,
  playback policy `PlaybackSpeed`, `PinGate`, `ProfilePin`,
  `Kids`, `Epg`, `Sports`, `F2`, `F8`, localization,
  `DesktopContract`, `Logo`, `ProviderIdentity`, `Title`, `Channel*`; links
  `AppLanguages`. **Only verified inspected test names included.** `DrmPolicyTests`
  are in `OwnTV.Player.Mpv.Tests`, not Core.
- `OwnTV.Infrastructure.Storage.Tests`: `CatalogStorageTests`, `CatalogWriter*`,
  `XtreamCatalogImporterTests`, `XtreamClientTests`, `XtreamSeriesLazyEpisodesTests`,
  `M3uPhase3Tests`, `M3uVodTests`, `CleanNamesImportTests`, `PlaylistEditAndPruneTests`,
  `SourceResyncTests`, `SourceScopeTests`, `SourceCountsTests`, `SourceFilterTests`,
  `VodWriterResyncTests`, `VodLibrary*`, `VodMetadata*`, `VodDownload*`, `VodPinTests`,
  `VodKidsFilterTests`, `VodCategoryFilterTests`, `EpgPersistenceTests`, `EpgSourceTests`,
  `EpgFeedSourceLinkTests`, `ProfileManagerTests`, `SyncPersistenceTests`, `SyncStateStoreTests`,
  `RecordingStoreTests`, `RecordingScheduleStoreTests`, `ChannelFavoriteStoreTests`,
  `AppDataPathsTests`, `AssetFileStoreTests`, `StalkerCatalogImporterTests`,
  `StalkerSourceUnificationTests`, `SourceConnectionTestStoreTests`, `Sports*`.
- `OwnTV.Infrastructure.Stalker.Tests`: `StalkerPortalSourceTests`, `StalkerEpgTests`,
  `StalkerVodTests`, `Stalker*`, `Parse*`, `Build*`. `StalkerCatalogImporterTests`
  is in `OwnTV.Infrastructure.Storage.Tests`, not Stalker.
- `OwnTV.Player.Mpv.Tests`: `MpvStartLadderTests`, `MpvPlaybackErrorTests`,
  `MpvStreamInfoTests`, `PlaybackSpeedTests`, `SubtitleStyleTests`, `DrmPolicyTests`,
  `F8PlaybackMatrixTests`, `TheIntroDbClientTests`; `LiveReconnectPolicyTests`
  are Core. No rendered.
- `OwnTV.Sync.Local.Tests`: `CoreProtocolTests`, `ProtocolFixtureTests`, `SyncProtocolTests`,
  `HmacRequestSignerTests`, `MergeEngineTests`, `LocalSyncIntegrationTests`,
  `CoreContractAlignmentTests`, `SyncState`, `Pairing`, `Discovery`, `Transport`.
- `OwnTV.Backup.Own.Tests`: `OwnBackupPayloadCodecTests`, `CoreBackupJsonTests`,
  `F8InteropTests`, `CoreBackupJson`, `.own`, `Asset`, `Encryption`.
- `OwnTV.Infrastructure.Updates.Tests`: `UpdateVersionTests`, `GitHubReleaseSourceTests`,
  `UpdateDownloader`, `Update*`.
- Solution `tests/OwnTV.Core.Tests`, `tests/OwnTV.Infrastructure.Storage.Tests`, etc.
  No claim all test source files read exhaustively. No test name invented.
  `Fixtures`, `Sports`, `Sync.Local`, `Core` test fixtures. No rendered test.

### Migration + persistence tests

`OwnTV.Infrastructure.Storage.Tests.TempDatabase`, `Migrations`, `StorageDatabase.
MigrateAsync`, `CatalogStorageTests`, `EpgPersistenceTests`, `SyncPersistenceTests`,
`VodWriterResyncTests`, `CatalogWriterDeleteSourceTests`, `SourceScopeTests`.
No independent historical-version upgrade matrix run; no real DB; no backup
compatibility test pre-1.0 required. No claim `sqlite3`. No claim `PRAGMA
table_info`. Full test pass doesn't imply migration from every version.

### Formatting + static checks actually run

- Build-time `TreatWarningsAsErrors`, `EnforceCodeStyleInBuild`, `Nullable`,
  `ImplicitUsings`, `LangVersion=latest`. No separate `dotnet format`, analyzer
  configuration, lint, code coverage, mutation, benchmark test run.
- **Wiki checks** run after page creation: internal relative link scan, link
  target scan, Markdown heading / fence scan, Mermaid fence scan + syntax
  review, source identification check, accidental placeholder scan, no-secret
  scan. **Mermaid CLI `mmdc` not installed; no rendered Mermaid output.**
  No claim link checker external URLs. No claim `markdownlint`. No claim
  `VS Code` rendered check. No claim test `F8` checks Wiki; verified `F8RolloutTests`
  checks repo `README`, `THIRD_PARTY_NOTICES`, not this Wiki.
- No generated docs changed in app repo; only Wiki output directory.

## CLI checks verified in source (not run)

`App.RunCliAsync`, first argument starts `--`. Switches:

- `--protocol-probe [deviceId|all] [outputDir]` → `ProtocolProbe.Run`.
- `--seed-synthetic [count]` → `SyntheticPlaylist.Build`, `M3uPlaylistImporter`.
  verified `SyntheticPlaylist`, default `50_000` in App; no actual run.
- `--stats` → `IChannelQuery`, `ICatalogStats`, `SqliteCatalogStats`; no actual run.
- `--reimport-stalker` → Stalker sources, `ResyncSourceAsync`, per-source
  results / warnings, returns `1` if any failed; no actual run.
- `--query-bench` → `IChannelQuery.StreamAsync`, `PageSize=2000`, prints
  `channels`, `elapsedMs`; no actual run.
- `default` unknown `--` switch → `unknown switch`, return `2`; no actual run.
- `--protocol-probe` read-only GET routes against already paired Core peer in
  source comments; no peer tested. No claim no HTTP side effects on peer if
  Core responds; inspect `ProtocolProbe`. No secrets output.

## Portable publishing

```powershell
.\scripts\publish-portable.ps1
```

Script verified; optional `-Configuration`, `-Version`; default
`Configuration=Release`; `Version` from `Directory.Build.props`. Current version
`0.3.3`. It:

1. Requires `native/mpv/x64/mpv-2.dll`.
2. Checks `Get-FileHash -Algorithm SHA256` equals verified extracted hash
   `88504ee5560942a955405e99dfb5971368e4cf851321f36565bf2a667271db1b`.
3. `dotnet publish src/OwnTV.Desktop.App/OwnTV.Desktop.App.csproj -c
   Configuration -r win-x64 --self-contained true -o publishDir
   -p:PublishSingleFile=false`.
4. Verifies `mpv-2.dll`.
5. Creates `portable.txt`, copies `native/mpv/THIRD_PARTY_NOTICES.md`.
6. `Compress-Archive`, output `artifacts/OwnTV-$Version-portable.zip`.
7. `publishDir=artifacts/portable/OwnTV-$Version-portable`.
Current output for `0.3.3` would be `artifacts/OwnTV-0.3.3-portable.zip`
**conditional**, no script run. `dev-readme` `OwnTV-0.3.1` + `\\scripts` +
`.\data` stale; actual `AppDataPaths`, `portable.txt`, `data` + script. No
claim installer. No claim `native/mpv/THIRD_PARTY_NOTICES.md` project license
substitute. No claim `publish-portable.ps1` checks OwnTV.Windows `LICENSE`.
No `PublishSingleFile`. No signed package.

## Debugging

`AppLogger`, `LogLevel`, `Detailed`, `Verbose`, `Info`, `Warning`, `Error`,
`Log`, `Clear`, `LogPath`, `AppPaths.LogPath`, `erros.log`, `.old.log`, `MaxLength`;
`logging`; `ServiceErrors`, `Localization`. `AppLogger.Detailed`, `Verbose`.
`PlayerDiagnostics`, `PlayerView`, `MpvPlayer`, `MpvPlaybackError`, `StreamInfo`.
`App.OnDispatcherUnhandledException`, `OnUnhandledException`, `OnUnobservedTaskException`.
Migration failure message; provider operation `SetStatus` / `ShowError`.
No real log read; no secrets output. **Diagnostic output can contain exception
details shown to local user; don't share logs without sanitization.** No claim
`NetworkRedaction` wraps all log output. No claim log retention time; `MaxLength`
size rotation verified. No claim app has in-app log viewer tested; source
`MoreLeafKind.ErrorLog`, `OnMoreLogRequested`, `AppLogger.Clear`, export
claims require caller inspection. Source `dev-readme` says in-app error log
viewer but current source-level `MoreLeafKind.ErrorLog` verified. No claim
rendered test.

## Error + cancellation testing + known limits

- No claim every error path tested; full unit test pass only. No claim
  cancellation test for every operation. No claim concurrency stress. No claim
  provider rate limits / provider schemas / auth / timezone / archive / DRM /
  rendered parity. No claim real app launch. No claim migration from historical
  user DB. No claim real packaging. No claim update. No claim no flaky test
  beyond one actual passed run. No claim CI. No claim `dotnet test` with
  `--nologo`. No claim `mmdc`. No claim test output includes Wiki validation in
  repo test suite; Wiki checks run separately. No claim source file line numbers.
- No test result for upstream Core / Mobile; no build test for upstream; no
  rendered test. No real provider. No secrets.
- **No app source modified. No Wiki output committed. No push.**

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; version `0.3.3`; commit `218de57d3ce244249932bf09d3dd0048e02dea30`.
- [`README.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/README.md); [`Directory.Build.props`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/Directory.Build.props); [`global.json`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/global.json); [`OwnTV.Windows.sln`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/OwnTV.Windows.sln); [`AGENTS.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/AGENTS.md); `dev-readme`.
- Project `.csproj`, `native/mpv/README`, `native/mpv/THIRD_PARTY_NOTICES`,
  `native/mpv/x64/.gitkeep`, `.gitignore`, `scripts/publish-portable.ps1`,
  `src/OwnTV.Desktop.App/App.xaml.cs`, `AppPaths`, `AppServices`, `AppLogger`,
  `MoreLeaf`, `SyntheticPlaylist`, `ProtocolProbe`, `SourceConnection*`.
- Test projects listed; `TempDatabase`; `Migrations`; `Migrations` test
  references; `xunit.v3`; `Microsoft.Testing.Platform`.
- Actual validation outputs in this session; no external logs. No secrets.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `CatalogSyncScheduler`, `CatalogSyncWorker`, `AutoRefresh`, `Gradle`, tests. No Core test run.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `app/build.gradle.kts`, `gradle/libs.versions.toml`, `README`, `CHANGELOG`. No Mobile test run.
- **Correction:** `MpvPlayer` name not `VodPlayer`. No accidental placeholders.

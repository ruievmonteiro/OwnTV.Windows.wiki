# Technology Stack

## Purpose

List verified runtimes, frameworks, libraries, native components, test tooling,
and packaging used by OwnTV.Windows at commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

| Layer | Verified technology | Evidence |
|---|---|---|
| Language / runtime | C#, .NET `10.0`, SDK `10.0.400`, `rollForward=latestFeature`, latest `LangVersion`, implicit usings, nullable enabled | `Directory.Build.props`, `global.json`, project files |
| Desktop UI | WPF `Application`, `Window`, `UserControl`, `HwndHost`, XAML; Windows Forms enabled; `Microsoft.Win32`; `System.Windows.Threading.DispatcherTimer`; `Dispatcher` | `OwnTV.Desktop.App`, `App.xaml`, `MainWindow`, `MpvHost`, `PlayerView`, project |
| Windows target | `net10.0-windows`; `OutputType=WinExe`; win-x64 packaging in verified publish script | `OwnTV.Desktop.App.csproj`, `scripts/publish-portable.ps1` |
| Shared target | `net10.0` | `Directory.Build.props`; project files |
| Compiler policy | `TreatWarningsAsErrors=true`, `EnforceCodeStyleInBuild=true`, `GenerateDocumentationFile=false`; product/company `OwnTV.Windows`; version `0.3.3` | `Directory.Build.props` |
| Persistence | SQLite; `Microsoft.Data.Sqlite` `10.0.15`; no ORM; forward-only migrations; WAL; `PRAGMA user_version` | `StorageDatabase`, `Migrations`, `CatalogWriter`, `CatalogImportSession`, `SqliteVodWriter`, `SqliteEpgStore` |
| Playback | libmpv `mpv-2.dll`; P/Invoke `MpvNative`; `MpvHandle`; `MpvLibrary.DllName="mpv-2"`; `MpvPlayer`; `MpvStartLadder`; mpv `gpu` / D3D11 / `auto-safe`; optional external process | `OwnTV.Player.Mpv`, `MpvHost`, `PlayerView`, `native/mpv/README.md`, `THIRD_PARTY_NOTICES.md` |
| Native pinned mpv | shinchiro/mpv-winbuild-cmake release `20261111`; mpv `v0.42.0-38-gbcde6b93c`; archive `mpv-dev-x86_64-20261111-git-bcde6b93cc.7z`; verified archive and extracted SHA256 values in `native/mpv/README.md`; pinned script rechecks extracted DLL SHA256 | `native/mpv/README.md`, `scripts/publish-portable.ps1` |
| HTTP | `HttpClient`; `SocketsHttpHandler`; automatic decompression; pooled connections; optional HTTP proxy; custom DNS (UDP / DNS-over-HTTPS); per-source User-Agent / Referer where implemented; `CancellationToken` | `NetworkClientFactory`, `DnsWire`, `XtreamClient`, `M3uPlaylistImporter`, `XmltvEpgSource`, `StalkerPortalClient`, `StalkerVodSource`, `AppServices` |
| JSON / XML | `System.Text.Json`, including `DeserializeAsyncEnumerable`; `System.Xml.XmlReader`; XMLTV streaming; M3U streaming | `XtreamCatalogParser`, `XtreamClient`, `M3uPlaylistParser`, `Stalker*Parser`, `XmltvEpgSource` |
| Application | `AppServices` composition root; async/await; `IAsyncEnumerable`; `IObservable<PlaybackState>`; `INotifyPropertyChanged`; `ObservableCollection`; events `CatalogChanged`, `EpgChanged`, `ProgressChanged`, `GeneralSettingsChanged`, `ProfilesChanged`; `ProfileManager`; `PinGate` | `AppServices`, `Application.Observables`, `TranslationSource`, `MainWindow`, `MoviesView`, `PlayerView` |
| Localization | `.resx`; `ResourceManager`; `TranslationSource`; `AppLanguages`; satellite `Strings.*.resx`; `CultureInfo`; current culture → Portuguese (`pt-PT`) explicit fallback → key; English `Strings.en-US.resx`; neutral `Strings.resx` is pt-PT | `Resources/Strings*.resx`, `Localization/TranslationSource`, `Localization/AppLanguages`, `SqliteLanguageSettingsStore`, `THIRD_PARTY_NOTICES.md` |
| Sync / backup | `OwnTV.Sync.Local`; `SyncCoordinator`; `MergeEngine`; HMAC request signing; `OwnTV.Backup.Own`; `OwnBackupPayloadCodec`; `AssetFileStore`; `.own`; `.own` facts / `BackupSection` | `SyncProtocol`, `SyncEndpointHandler`, `HmacRequestSigner`, `OwnBackupPayloadCodec`, `CoreBackupJson`, `F2BackupFacts`, `Migrations` |
| Optional metadata | `TmdbVodClient`; `TheIntroDbClient`; `EspnSportsSource`; provider metadata; TMDB scheme/artwork; `GitHubReleaseSource`; `UpdateDownloader` | `TmdbVodClient`, `Application.Playback.TheIntroDbClient`, `Infrastructure.Catalog`, `Infrastructure.Updates`, `AppServices`, `THIRD_PARTY_NOTICES.md` |
| Tests | xUnit v3 `4.0.3`; Microsoft.Testing.Platform; `OutputType=Exe`; `IsTestProject=true`; seven test projects; temporary SQLite databases; recorded fixtures | test projects under `tests`, `global.json`, `tests/**/TempDatabase.cs`, `Fixtures` |
| Portable packaging | `dotnet publish -r win-x64 --self-contained true`; `PublishSingleFile=false`; `portable.txt`; output `artifacts/OwnTV-$Version-portable.zip`; `native/mpv/THIRD_PARTY_NOTICES.md`; portable `data/` | `scripts/publish-portable.ps1`, `AppDataPaths`, `AppPaths` |
| Branding / native notices | Brand PNG/ICO, Plus Jakarta Sans fonts, application icon; mpv; upstream attribution; no DRM key material | `Resources`, `native/mpv`, `THIRD_PARTY_NOTICES.md` |

## Implementation

All production projects use `Microsoft.NET.Sdk`. `Directory.Build.props` supplies
shared target framework `net10.0`, but `OwnTV.Desktop.App` overrides it with
`net10.0-windows`. Only `Microsoft.Data.Sqlite` is a production package reference
in the inspected project files; other components are repository projects or
framework libraries. Test projects reference xUnit v3. No ORM, external DI
container, second playback engine, WinRT, Media Foundation, SOCKS, or per-source
proxy override is added by the verified network factory.

`NetworkClientFactory.Create` builds `SocketsHttpHandler`; it applies `WebProxy`
only when `ProxyConfig.Usable`. `ProxyConfig` is an app-wide HTTP proxy, not
SOCKS; `ProxyConfig.ToUri` emits an `http://` URI. When proxy is not usable,
custom DNS can be applied; inspected DNS supports A / AAAA, UDP port 53 or custom
port, and DNS-over-HTTPS `application/dns-message`, falling back to platform DNS
on custom-server errors. `BoundedDns` has timeout / stale-answer behavior. These
implementation details do not imply provider certification.

## Dependencies

```mermaid
flowchart TD
    Desktop[OwnTV.Desktop.App] --> Core[OwnTV.Core]
    Desktop --> Application[OwnTV.Application]
    Desktop --> Catalog[OwnTV.Infrastructure.Catalog]
    Desktop --> Storage[OwnTV.Infrastructure.Storage]
    Desktop --> Network[OwnTV.Infrastructure.Network]
    Desktop --> Stalker[OwnTV.Infrastructure.Stalker]
    Desktop --> Player[OwnTV.Player.Mpv]
    Desktop --> Sync[OwnTV.Sync.Local]
    Desktop --> Backup[OwnTV.Backup.Own]
    Desktop --> Updates[OwnTV.Infrastructure.Updates]
    Catalog --> Core
    Catalog --> Storage
    Storage --> Core
    Storage --> Backup
    Application --> Core
    Player --> Core
    Player --> Application
    Sync --> Core
    Sync --> Application
    Backup --> Core
    Native[mpv-2.dll] --> Player
```

Full verified project graph: [Dependency Graph](Dependency-Graph.md).

## Error handling

- `TreatWarningsAsErrors` makes warnings fail build; code-style enforcement is on.
- `StorageDatabase.MigrateAsync` wraps migration failure; `App.OnStartup` shuts
  down after displaying an error.
- Network errors are provider-specific; see [HTTP Client](HTTP-Client.md),
  [Xtream Integration](Xtream-Integration.md), [M3U Integration](M3U-Integration.md),
  [Stalker Integration](Stalker-Integration.md).
- Native mpv initialization / command failures map to `MpvPlayer.MpvUnavailableException`
  or `MpvPlaybackError`; unsupported DRM stops current output and refuses
  unprotected playback.
- `AppLogger` swallows diagnostic-write failures. `NetworkRedaction` exists for
  diagnostic output; no secrets are recorded in this Wiki.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA | Windows | Verification status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Kotlin / Android Core; Room; Android WorkManager; `libmpv` + ExoPlayer according to Mobile README; GPL-3. | Kotlin `2.4.20`; Jetpack Compose; Android `net` replacement is not Windows; Mobile pins `owntvCore=1.0.72`; Gradle `9.4.0`; compile SDK `37`, min SDK `26`, target SDK `36`. | .NET 10 WPF; SQLite; single mpv; Windows Forms only in project; C# ports. | Partially verified | Platform frameworks, persistence versioning, and playback counts differ. No claim that Mobile `compileSdk` / `targetSdk` applies. | Verify runtime provider behavior separately; inspect upstream full build only if needed. |

OwnTV_Mobile `README.md` says dual playback `libmpv (FFmpeg)` + ExoPlayer and
Core release notes mention ExoPlayer, but Windows source has no ExoPlayer
reference. OwnTV_Core source and OwnTV.Windows releases are not silently mixed;
upstream details here are attributed to their inspected repositories.

## Known limitations

- Native `mpv-2.dll` is ignored by Git and must be fetched or supplied; local
  presence in a checkout is not proof of a committed dependency.
- No package restore test from a clean machine, native DLL redownload, publish
  package test, or installer test was run for this task. Build used an existing
  local `native/mpv/x64/mpv-2.dll`.
- No real-device, real-provider, DRM, rendering, accessibility, localization,
  packaging, or provider certification test was run.
- No separate `LICENSE` for OwnTV.Windows was found; upstream GPL-3 does not
  establish Windows licensing. See [GPL-3 Attribution](GPL-3-Attribution.md).

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified.
- [`Directory.Build.props`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/Directory.Build.props)
- [`global.json`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/global.json)
- [`OwnTV.Windows.sln`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/OwnTV.Windows.sln)
- [`src/OwnTV.Desktop.App/OwnTV.Desktop.App.csproj`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/OwnTV.Desktop.App.csproj)
- [`src/OwnTV.Infrastructure.Storage/OwnTV.Infrastructure.Storage.csproj`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Storage/OwnTV.Infrastructure.Storage.csproj)
- [`src/OwnTV.Infrastructure.Network/NetworkClientFactory.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Network/NetworkClientFactory.cs)
- [`src/OwnTV.Core/F2/NetworkConfig.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/F2/NetworkConfig.cs)
- [`src/OwnTV.Player.Mpv/MpvPlayer.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Player.Mpv/MpvPlayer.cs)
- [`src/OwnTV.Player.Mpv/MpvStartLadder.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Player.Mpv/MpvStartLadder.cs)
- [`native/mpv/README.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/native/mpv/README.md)
- [`scripts/publish-portable.ps1`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/scripts/publish-portable.ps1)
- [`THIRD_PARTY_NOTICES.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/THIRD_PARTY_NOTICES.md)
- **Upstream Core:** `ahXN00/OwnTV_Core`, tag `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `README.md`, `CHANGELOG.md`, `build.gradle.kts`, `gradle/libs.versions.toml`, `LICENSE`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `README.md`, `build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`, `LICENSE`.

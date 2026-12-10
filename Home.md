# OwnTV.Windows — Technical Documentation

## Purpose

OwnTV.Windows is a native Windows client for OwnTV. At inspected commit
[`218de57d3ce244249932bf09d3dd0048e02dea30`](https://github.com/ruievmonteiro/OwnTV.Windows/commit/218de57d3ce244249932bf09d3dd0048e02dea30),
the application version in `Directory.Build.props` is `0.3.3`. The repository
describes a WPF + `libmpv` client reimplementing the OwnTV mobile experience;
it does not claim to be officially connected to the original OwnTV developers.

The primary implementation targets `net10.0-windows`. Shared domain, application,
catalog, persistence, synchronization, player, and infrastructure projects target
`net10.0`. Build and test requirements are recorded in
[Build and Testing](Build-and-Testing).

## Supported source kinds

Verified `Source.Kind` values are `m3u`, `xtream`, and `stalker`. M3U accepts
M3U/M3U8 content from a local file or HTTP(S) origin. Xtream imports Live TV,
Movies, and Series from an Xtream Codes panel. Stalker imports a Ministra /
Stalker portal. Source configuration and import entry points are documented in
[Source Management](Source-Management), [Xtream Integration](Xtream-Integration),
[M3U Integration](M3U-Integration), and [Stalker Integration](Stalker-Integration).

## Architecture overview

- [Application Architecture](Application-Architecture) — composition,
  execution, data flow, dependencies, error handling.
- [Repository Structure](Repository-Structure) — solution, projects, tests,
  native components, scripts, documentation.
- [Component Responsibilities](Component-Responsibilities) — ownership of
  domain, application, infrastructure, playback, synchronization, and UI work.
- [Dependency Graph](Dependency-Graph) — verified project references.
- [Domain Model](Domain-Model) — verified domain records and identities.
- [Data Persistence](Data-Persistence) — SQLite schema, transactions,
  locations, sensitive fields, migrations, caches.
- [Windows Architecture](Windows-Architecture) — WPF shell, views, native
  rendering, dispatcher, navigation, state, localization, background work.

## Features

- [Integrations Overview](Integrations-Overview)
- [Catalog and Synchronization](Catalog-and-Synchronization)
- [Source Management](Source-Management)
- [Live TV](Live-TV)
- [Movies](Movies)
- [Series](Series)
- [Playback and EPG](Playback-and-EPG)
- [Catalog query and filtering](Catalog-and-Synchronization#catalog-queries-and-filtering)
- [Catch-up and timeshift](Playback-and-EPG#catch-up-and-timeshift)

## Porting and limitations

- [Feature Parity Matrix](Feature-Parity-Matrix) — verified comparisons with
  OwnTV_Core `core-1.0.72`, OwnTV_Mobile, and OwnTV.Windows; unknown areas are
  marked explicitly.
- [Known Differences](Known-Differences)
- [Known Limitations](Known-Limitations)
- [Upstream References](Upstream-References)
- [GPL-3 Attribution](GPL-3-Attribution)
- [ADR Index](ADR-Index) — no ADRs are recorded at the inspected commit.

## Source identification

Every technical page identifies repository, version or commit, repository-relative
file, class, method when relevant, verification status, dependencies, error
handling where relevant, upstream comparison where relevant, known limitations,
and source links. Evidence is classified **Verified**, **Partially verified**,
**Inferred**, **Unknown**, or **Planned**. Source links are immutable links pinned
to commit `218de57d3ce244249932bf09d3dd0048e02dea30`; no line numbers are invented.

## Scope boundary

OwnTV.Windows is the only project documented as actively developed. OwnTV_Core
and OwnTV_Mobile are independent third-party GPL-3 reference implementations,
not projects maintained by this repository. OwnTV_Core is inspected only at tag
`core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`. OwnTV_Mobile
is inspected at verified checkout commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`.
No OwnTV.Windows configuration pinning a Mobile SHA was found.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`.
- **Version:** `0.3.3`, tag `0.3.3`, commit `218de57d3ce244249932bf09d3dd0048e02dea30`.
- **Verification status:** Verified from Git, repository configuration, source,
  tests, and inspected documentation at the cited commit.
- [`README.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/README.md) — project purpose and references.
- [`Directory.Build.props`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/Directory.Build.props) — version and shared compiler settings.
- [`OwnTV.Windows.sln`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/OwnTV.Windows.sln) — solution projects.
- [`src/OwnTV.Desktop.App/App.xaml.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/App.xaml.cs) — `App.OnStartup`, `App.OnExit`, `App.RunCliAsync`.
- Existing Wiki at output directory `OwnTVWindows.wiki`; partial pages from an incomplete prior agent were inspected, verified, corrected, completed, and cross-linked. Only Markdown inside this Wiki directory was modified. No commit or push. A pre-existing uncommitted OwnTV.Windows change in `src/OwnTV.Desktop.App/Views/MainWindow.xaml.cs`, plus untracked `.opencode/` and `OwnTV.Desktop.App.exe.lnk`, were left untouched; the OwnTV.Windows working tree is not claimed clean.

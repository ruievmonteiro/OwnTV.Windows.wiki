# ADR Index

## Purpose

Index verified Architecture Decision Records for OwnTV.Windows at commit
`218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`. No minor ADRs
are created. No ADR is invented from implementation details, release history,
upstream documentation, source comments, or repository `ToDo`.

## Overview

**No ADRs have been recorded.** Inspection found no ADR directory, no individual
ADR pages, no `Architecture Decisions` collection in repository `docs`. No ADRs
have been recorded in repository `docs`, `README`, `dev-readme`, `AGENTS`,
`THIRD_PARTY_NOTICES`, or source-level design notes. `docs/design` contains
style guides only. Initial Wiki contained placeholder `Home.md`; a partial failed
agent added pages, but no individual ADR pages. Final Wiki contains verified
technical pages, not recorded architectural-decision records. Repository
instructions permit ADRs for important decisions but don't require one. No
important architectural decision with sufficient recorded rationale,
alternatives, consequences, context, status, and references was verified, so
none is created.

## Individual ADRs

_No individual ADRs recorded._ Links are intentionally omitted; navigation
links must target existing pages. This isn't an empty placeholder for future
ADRs, it is a verified absence statement at inspected commit.

## Verified implementation choices (not promoted to ADRs)

These are source-level facts, not recorded architectural-decision records:

- `OwnTV.Core` says no I/O / UI / platform; `AppServices` says composition
  root; views don't construct infrastructure (with verified `MainWindow`
  exception documented). No recorded rationale / alternatives sufficient for ADR.
- `StorageDatabase` says SQLite, no ORM; `Migrations` says forward-only;
  source comment doesn't prove full decision process. No ADR.
- `MpvPlayer`, `PlaybackCapabilities`, `MpvStartLadder`, `DrmPolicy` state
  intent for single mpv + no DRM + no second engine + no unprotected fallback;
  no recorded alternatives / consequences document. No ADR. Verified runtime
  gaps for external-player ordering + `Unknown` scheme-name round-trip aren't
  ADRs. No change.
- `SqliteEpgStore`, `Sqlite*`, provider importers, `CatalogWriter`, `Sync*`,
  `.own`, `LocalSync`, `Mpv`, `WPF`, `MpvHost`, `TranslationSource`; no ADR
  rationale. No minor ADRs.
- `M3uPlaylistParser`, `Xtream`, `Stalker`, `Catalog`, `EPG`, `Catchup`,
  `SyncScopeChoice`, catalog-shrink protection, `SourceFilter`, `Profile`, `PinGate`;
  no recorded decision records.
- `EpgFeed`, `EpgPriority`, `Xmltv`, `Xtream`, `Stalker`, `M3U`, `CatchupUrl`,
  `CatchupResolver`, `ArchiveGuidePlan`, `GuideView`, `PlayerView`. No ADR.
- `Directory.Build.props`, `global.json`, `native/mpv/README`, `DrmPolicy`,
  `SyncProtocol`, `PairingState`, `HmacRequestSigner`. No ADR.
- No claim source comment `OwnTV_Core` reference itself is an ADR. No claim
  upstream Core has relevant ADR at tag `core-1.0.72`; upstream repository
  search for ADR wasn't claimed. No claim upstream Mobile ADR. No private
  sources.

## Evidence status + known limitations

**Verified:** no ADRs in inspected repository; no individual ADR output
created. **Unknown:** historical design decisions not recorded in repo / Wiki;
commit history messages inspected only briefly for current commit history, not
mine as ADR evidence. **Not planned:** no requirement to create ADRs unless an
important architectural decision is actually supported. No rendered test. No
claim architecture has no reasoning anywhere; it says no recorded ADRs.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`, version `0.3.3`, commit `218de57d3ce244249932bf09d3dd0048e02dea30`.
- `git ls-files`, repository `docs`, `docs/design`, `README`, `dev-readme`,
  `AGENTS`, `THIRD_PARTY_NOTICES`, `ToDo`, `.opencode` (not ADR evidence);
  `src`, `tests`, `native`, `scripts`, `Directory.Build.props`, `global.json`.
- [`docs/design/ui-style-guide.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/docs/design/ui-style-guide.md); [`docs/design/action-sheet-style.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/docs/design/action-sheet-style.md).
- Wiki output directory inspected: initial placeholder `Home.md`; partial pages
  + `_Sidebar` from incomplete prior agent. Final `_Sidebar` navigation checked;
  no ADRs created.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`; no claim ADR scan upstream.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`; no claim ADR scan upstream.
- No source change. No commit / push.

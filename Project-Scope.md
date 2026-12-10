# Project Scope

## Purpose

Define verified scope and exclusions of OwnTV.Windows without implying complete
feature parity or provider certification.

## Overview

OwnTV.Windows documents and implements a Windows client for user-configured
sources. Verified source kinds are `m3u`, `xtream`, and `stalker`. The
application does not itself construct a source named `m3u` containing bundled
content; users provide a local playlist, HTTP(S) playlist, Xtream account, or
Stalker portal.

The repository says OwnTV.Windows is not officially connected to original
OwnTV or its developers. Upstream OwnTV_Core and OwnTV_Mobile are reference
projects, not projects developed or maintained by OwnTV.Windows. OwnTV_Mobile
states that the app provides no channels, playlists, subscriptions, streams, or
media content and that users are responsible for legally accessible sources;
this statement is verified for OwnTV_Mobile, not used to infer extra Windows
copyright or licensing terms.

## Implementation

### In scope verified in source

- Source add/edit/re-sync/delete; per-source provider options; Live / Movies /
  Series scope; source filters; source tests where implemented.
- Live channels, radio flag, categories, guide, favorites, watch history,
  per-profile policy, catch-up where provider data supports it.
- Movies, series, episodes, categories, sorting/search, posters/metadata,
  per-profile favorites/hidden/progress/history, optional downloads.
- Xtream, M3U/M3U8, Stalker; XMLTV EPG; provider EPG; cached guide; playback;
  optional external player; local sync; backup; recordings; Sports; updates;
  localization.
- Windows CLI diagnostic switches documented in [Build and Testing](Build-and-Testing.md).

### Explicitly not claimed

- No complete OwnTV_Mobile / OwnTV_Core feature parity; unknown cells in
  [Feature Parity Matrix](Feature-Parity-Matrix.md).
- No verified DRM-enabled playback; recognized non-`None` DRM schemes are
  refused in-app. No key material or unprotected in-app fallback. Verified
  `Unknown` scheme-name round-trip and external-player ordering discrepancies;
  not unconditional refusal of every raw scheme string.
- No bundled IPTV content or legal authorization for third-party streams.
- No real-provider, real-device, packaging, or rendered-UI validation performed
  for this Wiki; only automated tests and source inspection.
- No ADRs recorded; see [ADR Index](ADR-Index.md).

## Dependencies

Scope depends on verified contracts in `OwnTV.Core.Ports`, provider-specific
implementations, SQLite persistence, local sync protocols, and platform WPF /
libmpv support. Optional features are not treated as implemented merely because
a settings control or model property exists.

## Error handling

Unsupported source kinds are rejected by `ResyncSourceAsync`. `SourceTestResult.Unsupported`
is returned by `SourceConnectionTester.TestAsync` for kinds other than verified
supported tests. Unsupported DRM returns `DrmPolicy.UnsupportedErrorCode` when
`DrmPolicy.Parse` maps the scheme to non-`None`, subject to verified
scheme-name + external-player discrepancies. Unknown or incomplete upstream
comparisons remain **Unknown**, not assumed
absence. See [Known Limitations](Known-Limitations.md).

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| Headless engine and canonical contracts; source-specific features exceed Windows in inspected paths. | Android phone/tablet shell; dual playback; broader features in README; three source kinds. | Native Windows WPF; single in-app mpv; three source kinds; partial parity. | Partially verified | Platform and feature gaps; some README items are upstream-only or unknown on Windows. | Build verified feature matrix from runtime tests; do not infer unlisted parity. |

## Known limitations

- Project `README.md` says some functionality is not fully implemented.
- Rendered `HeroVersions`, although visible under conditions, has no verified
  click behavior or version data; recorded in `ToDo.md`.
- Source testing support is kind-specific; Xtream `TestSourceAsync` returns
  `Unsupported` in `SourceConnectionTester.TestAsync`, while Xtream account
  checks exist in specific import/detection paths.
- No OwnTV.Windows root `LICENSE` at inspected commit.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified.
- [`README.md`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/README.md) — port status and no official connection.
- [`src/OwnTV.Core/Domain/Domain.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/Domain/Domain.cs) — `Source.Kind`, source fields.
- [`src/OwnTV.Infrastructure.Catalog/M3uPlaylistImporter.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Infrastructure.Catalog/M3uPlaylistImporter.cs) — `Kind`, `ImportAsync`, `ImportAllAsync`.
- [`src/OwnTV.Desktop.App/AppServices.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/AppServices.cs) — `ImportPlaylistAsync`, `ImportXtreamSourceAsync`, `ImportStalkerLibraryAsync`, `ResyncSourceAsync`, `DeleteSourceAsync`.
- [`src/OwnTV.Desktop.App/SourceConnectionTester.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/SourceConnectionTester.cs) — `TestAsync`, `TestM3uAsync`, `TestStalkerAsync`.
- [`src/OwnTV.Desktop.App/Views/PlayerView.xaml.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Desktop.App/Views/PlayerView.xaml.cs) — `StartPlaybackCoreAsync`, `ShouldUseExternalPlayer`.
- [`src/OwnTV.Core/Playback/DrmPolicy.cs`](https://github.com/ruievmonteiro/OwnTV.Windows/blob/218de57d3ce244249932bf09d3dd0048e02dea30/src/OwnTV.Core/Playback/DrmPolicy.cs) — `DrmScheme`, `DrmPolicy`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `README.md`, verified checkout; no content claim attributed to Windows.
- **Upstream Core:** `ahXN00/OwnTV_Core`, tag `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`.

# GPL-3 Attribution

## Purpose

Record verified GPL-3 attribution for OwnTV.Windows documentation,
OwnTV_Core, OwnTV_Mobile, other third-party notices, and source-use boundaries.
This page documents attribution; it isn't legal advice. No copyright holder,
license addition, source relicensing, or upstream ownership is invented.

## OwnTV.Windows status

- **Repository:** `ruievmonteiro/OwnTV.Windows`.
- **Version:** `0.3.3`, tag `0.3.3`.
- **Commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`.
- **Verification:** verified no `LICENSE`, `COPYING`, `COPYRIGHT`, `NOTICE`
  project-root license file and no Git-committed GPL license matching root
  license at inspected commit. **OwnTV.Windows license: Unknown.** No claim
  OwnTV.Windows itself is GPL-3, proprietary, MIT, or any other license.
- `THIRD_PARTY_NOTICES.md` records third-party attribution but isn't a
  substitute for project `LICENSE`. No root `CHANGELOG`. No private URL.
- No upstream source code is reproduced in this Wiki. No application source is
  modified. No project `LICENSE` is created. No commit / push.

## Upstream OwnTV_Core attribution

- **Repository:** `ahXN00/OwnTV_Core`, URL `https://github.com/ahXN00/OwnTV_Core`.
- **Tag:** `core-1.0.72`.
- **Immutable commit:** `2f5ff5368fd9218511a7632f44a3a97847aca359`.
- **License:** `LICENSE` in tag; GNU General Public License Version `3`,
  `29 June 2007`; Free Software Foundation `https://fsf.org/`; license text
  says verbatim copies permitted but changes not allowed. **GPL-3.** No claim
  Core has no other notices; no invented copyright holder. Upstream license
  link verified in OwnTV.Windows `THIRD_PARTY_NOTICES`:
  `https://github.com/ahXN00/OwnTV_Core/blob/core-1.0.72/LICENSE`.
- **Upstream project copyright notice:** no additional project copyright holder
  was verified; not invented. The GPL license's FSF copyright notice for the
  license document itself isn't confused with OwnTV_Core project copyright.
- **No silently substituted version.** No other Core tag. No claim tag `master`
  / `main`. No Core source vendored. No claim Wiki translation counts as source
  code. No claim independent reimplementation is GPL-unaffected without
  checking applicable derivation; this Wiki simply doesn't copy source.
- **Localized strings attribution verified in `THIRD_PARTY_NOTICES`.** OwnTV_Core
  tag `core-1.0.72`, full commit `2f5ff5368fd9218511a7632f44a3a97847aca359`. Android resources `core/src/main/res/values-*/`; `strings.xml`,
  `strings_content.xml`, `strings_features.xml`, `strings_player.xml`,
  `strings_settings.xml`, `strings_setup.xml`; generated `Strings.*.resx`;
  EN-US source matching + placeholder conversion documented. No actual upstream
  strings reproduced. No claim adult-category / PIN reimplementation uses
  upstream source vendored. Repository `THIRD_PARTY_NOTICES` says 26 satellite
  resource files; verified checkout has 28 `Strings.*.resx` satellites plus
  neutral `Strings.resx`, and `AppLanguages` lists 28 cultures. This count
  discrepancy in repository attribution doesn't prove upstream contents.
- **Independent reimplementation attribution verified in `THIRD_PARTY_NOTICES`.**
  F5 home-feed, download-ramp, transfer-rate, episode-order, recording and
  reminder rules; F7 Sports; F8 validation + rollout; F6 localized strings,
  adult-category, PIN-door. No upstream source file is vendored in verified
  sections. Source-level comments about other ports are verified separately;
  no claim no upstream-derived code anywhere.
- **Full license reproduction not required in this Wiki** because no upstream
  source code is copied. No claim to remove notices from upstream checkout;
  no upstream checkout modified. No claim GPL copyright/license notices in
  app binaries are inspected. No claim package output has all notices tested.

## Upstream OwnTV_Mobile attribution

- **Repository:** `ahXN00/OwnTV_Mobile`, URL `https://github.com/ahXN00/OwnTV_Mobile`.
- **Commit:** `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`.
- **Version / tag:** no exact release version or pinned Mobile SHA in
  OwnTV.Windows; `git tag --points-at HEAD` empty; `git describe --tags` output
  `v1.1.2-20-g04db02b` isn't substituted as pinned version. No invented version.
- **License:** `LICENSE`; GNU General Public License Version `3`, `29 June 2007`;
  FSF; **GPL-3.** No claim OwnTV_Mobile itself has no other notices; no
  invented copyright holder. `README` says original not derived + built with
  AI; doesn't change license finding. No claim OwnTV.Windows uses Mobile code.
- **Upstream attribution** `README`, `LICENSE`, `app`, `baselineprofile`, `tools`,
  `extras`, `gradle`, `THIRD_PARTY_NOTICES` in Mobile if present; no claim all
  were read. OwnTV.Windows `THIRD_PARTY_NOTICES` lists OwnTV_Mobile repo;
  no private URL. No Core + Mobile source mixed. No claim Mobile project
  maintained by OwnTV.Windows.

## OwnTV.Windows `THIRD_PARTY_NOTICES` inventory

### Verified third-party items

1. **OwnTV TV reference brand assets + fonts.** Source `https://github.com/ahXN00/OwnTV`
   (GPL-3.0); assets `Resources/Brand/owntv_icon.png`, `owntv_logo.png`,
   `Resources/Fonts/*.ttf`; repository attribution names `ahXN00/OwnTV` and its
   `LICENSE`; this Wiki doesn't rely on a moving-branch URL as evidence.
   No claim assets were relicensed by this Wiki. No claim `OwnTV.Desktop.App`
   uses `Resources/Brand/owntv_icon.png` unless verified; actual `App.xaml`
   `Resources/Brand`, `owntv_icon`, `owntv_logo`, fonts; `.csproj` application
   icon + brand PNG + fonts. Asset byte content not inspected. No secrets.
2. **Canonical technical references.** OwnTV_Mobile + OwnTV_Core, not claim
   connected original OwnTV developers. `OwnTV.TV` name source `OwnTV` in
   repo notice not OwnTV.Windows. No private URLs. No claim other repository
   code vendored.
3. **OwnTV_Core `core-1.0.72`.** Full SHA `2f5ff...`, GPL-3.0; F5 / F6 / F7 /
   F8 details in [Localization](Localization.md), [Project Overview](Project-Overview.md),
   [Upstream References](Upstream-References.md). `F5` home feed / download
   ramp / transfer rate / episode order / recording / reminders; `F7` Sports;
   `F8` validation + rollout; `F6` `.resx`; no source file vendored. `F8`
   fixtures / flags no third-party code / key / service. `F7` ESPN details
   separate. No claim F5/F6/F7/F8 include every feature.
4. **F7 ESPN public Sports data.** Source `https://site.api.espn.com`,
   `https://site.web.api.espn.com`, read-only JSON; no account / API key /
   WorkerOwnTV relay / custom server; no ESPN code / assets vendored; team
   crests runtime `a.espncdn.com` ESPN 96px resizer; `SportsCatalog`, `Sports*`,
   `FileSportsCache`, `F8SportsCache`, `SportsF7*`; recorded trimmed fixtures
   under `tests/OwnTV.Infrastructure.Storage.Tests/Fixtures/Sports/` from tag;
   no production data. `Sports` independent reimplementation. No private URL.
   No claim external ESPN terms beyond repo statement. No claim live test.
5. **libmpv / mpv.** Project `mpv.io`, source `https://github.com/mpv-player/mpv`;
   license **GPL-2.0-or-later**, not OwnTV.Windows GPL-3 inference. Windows
   provider `https://github.com/shinchiro/mpv-winbuild-cmake`, pinned release
   in `native/mpv/README`. Binary `mpv-2.dll`, not committed; 121 MB upstream
   note; local ignored DLL possible; no DLL content checked. `native/mpv/THIRD_PARTY_NOTICES`
   points to further notices. P/Invoke only; no second engine. No claim FFmpeg
   license separately read; no key. No claim rendered test.
6. **TheIntroDB.** Service `https://theintrodb.com`, API `https://api.theintrodb.org/v4`;
   read-only `/v4/media`; only TMDB id, optional season / episode, file duration,
   optional user Bearer key; no server relay; no credential bundled; no playback
   impact on lookup failure. Terms `https://theintrodb.com/terms`. No secret.
   `TheIntroDbClient`, `SkipSegment`. No claim no GPL separate upstream;
   statement “Skip data used under published client-side terms” recorded.
   No actual key output.
7. **OwnTV TV + brand + native notices.** `native/mpv/THIRD_PARTY_NOTICES`;
   no claim full native license inventory reproduced. No private value.

### Source-level upstream provenance also verified

- `src/OwnTV.Core/Sports/SportsCatalog.cs` says generated from OwnTV_Core
  `core-1.0.72` `SportsCatalog.kt`; do not edit by hand.
- `src/OwnTV.Desktop.App/Views/StageGlyph.cs` references OwnTV_Core
  `core-1.0.72` `StageGlyph.kt`; `OwnTVPalette`, `StagePalette`,
  `SquircleShape`, `MobileGlass`, `MobileMotion` source comments reference
  OwnTV_Mobile / OwnTV_Core shared components. No claim every file contains
  an inline copyright / GPL notice; project-level `THIRD_PARTY_NOTICES`
  attribution is recorded. No upstream file is copied into this Wiki.

### OwnTV.Windows app components not upstream source

`OwnTV.Core` except generated / ported components separately identified;
`OwnTV.Application`, `OwnTV.Desktop.App`, `OwnTV.Player.Mpv`,
`OwnTV.Infrastructure.*`, `OwnTV.Sync.Local`, `OwnTV.Backup.Own`, tests,
documentation in OwnTV.Windows are not automatically relabeled as upstream.
No claim upstream projects are maintained.
No claim ownership transfer.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`, version `0.3.3`, commit `218de57d3ce244249932bf09d3dd0048e02dea30`, verification Verified from `git ls-files`, `git ls-tree`, `THIRD_PARTY_NOTICES`, `native`, app XAML / project / source, no `LICENSE`.
- `THIRD_PARTY_NOTICES.md`; `README.md`; `native/mpv/README.md`; `native/mpv/THIRD_PARTY_NOTICES.md`; `Directory.Build.props`; `OwnTV.Desktop.App.csproj`; `App.xaml`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `LICENSE`, `CHANGELOG`, `THIRD_PARTY_NOTICES`, `core/src/main/res`, verified tag.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `LICENSE`, `README`, `CHANGELOG`, `settings.gradle.kts`, `app/build.gradle.kts`, `gradle/libs.versions.toml`, verified checkout.
- **Third-party:** OwnTV TV, `mpv`, shinchiro/mpv-winbuild-cmake, ESPN, TheIntroDB, FSF; no secrets / private URLs.
- No source copy. No rendered package license test. No legal conclusion beyond source evidence. No commit / push.

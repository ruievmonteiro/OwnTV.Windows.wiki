# Localization

## Purpose

Document verified `.resx`, `TranslationSource`, `AppLanguages`, satellite
resources, fallback, culture switching, persistence, XAML / code callers,
source attribution, errors, testing, limitations, upstream comparison at
OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Overview

`TranslationSource`, singleton `TranslationSource.Instance`, `ResourceManager`.
Resource base `OwnTV.Desktop.App.Resources.Strings`, type assembly. `Strings.resx`
neutral + `Strings.{culture}.resx`. `AppLanguages`, `Culture`, `CultureInfo`,
`Normalize`, `English`, `Portuguese`. `SqliteLanguageSettingsStore`, `LanguageSettings`.
App `SaveLanguageAsync`, `Language`, `LanguageSettings`. `SetCulture`.
`OnLanguageChanged`. XAML `[key]` indexer. Code uses `T.Get`. `TranslationSource.Get`.
No separate `IStringLocalizer`. No claim hard-coded strings in every view are
localized. No claim every key exists in every satellite. No rendered test.

## Verified supported languages

`AppLanguages` actual normalized list must be read in source; don't invent count
from upstream. Repository `THIRD_PARTY_NOTICES` says OwnTV_Core tag `core-1.0.72`
provides 26 satellite resource files converted into `Strings.*.resx`, but that
is upstream attribution, **not proof OwnTV.Windows has 26 languages**.
OwnTV_Mobile README says 26 languages in Mobile; **not applied to Windows**.
Inspected OwnTV.Windows `Resources/Strings*.resx` includes verified satellite
files listed in [Repository Structure](Repository-Structure.md); not exhaustive
key coverage. At this checkout, `Resources/Strings.*.resx` contains **28
satellite** files, plus neutral `Strings.resx`; `AppLanguages` lists **28
cultures**. This is a file / culture count, not a claim every key exists in
every satellite. Neutral pt-PT `Strings.resx`, complete English
`Strings.en-US.resx`, verified `Strings.pt-PT`, `Strings.pt-BR`, `Strings.es-*`,
`Strings.fr`, `Strings.de`, `Strings.it`, `Strings.ar`, etc. No claim
right-to-left layout. `AppLanguages` fallback. No actual localized values
reproduced. No private / generated `.resx` content added. The repository
`THIRD_PARTY_NOTICES` note saying **26** satellite resource files comes from
OwnTV_Core attribution, not a count of this checkout; OwnTV_Mobile README's
26-language statement is not applied to Windows. Verified counts were checked
against `Resources` and `AppLanguages`.

## Culture switching

`AppServices.InitializeAsync` loads `LanguageSettingsStore`, `T.SetCulture(Language.Culture)`.
`AppServices.SaveLanguageAsync(culture,ct)`, `AppLanguages.Normalize`, `LanguageSettings`.
`CultureInfo.DefaultThreadCurrentCulture`, `CultureInfo.DefaultThreadCurrentUICulture`,
`CultureInfo.CurrentCulture`, `CultureInfo.CurrentUICulture`. `_culture`.
Property change `PropertyChanged(null)`, `PropertyChanged("Item[]")`;
`LanguageChanged`. XAML bound labels reevaluate on `PropertyChanged`; code
callers update on `LanguageChanged`. No claim every runtime string refreshes
unless handler. `MainWindow.OnLanguageChanged`, `GuideView.OnLanguageChanged`,
`MoviesView`, `PlayerView`, `SettingsView`. `T.LanguageChanged`. `Language`
source key `language`, `language.culture`, actual persistence key not invented;
`SqliteLanguageSettingsStore`. No claim OS locale is followed when explicitly
saved language exists; `AppLanguages.Normalize`. `App` `Language` resource
fallback details in `TranslationSource`. No secrets.

## Fallback

`Resources.GetString(key,_culture)`, then `Resources.GetString(key,CultureInfo.GetCultureInfo(AppLanguages.Portuguese))`,
then key. No separate English fallback in `TranslationSource`; English is
available in resource files, but fallback resource query is Portuguese. If key
exists in neither current culture nor Portuguese nor neutral according
`ResourceManager`, key returns. `string.Format(_culture,value,args)`. No claim
`CultureInfo.InvariantCulture`. No claim satellite assemblies are generated
beyond `.resx`. No invented translation keys. No claim unknown key is hidden.

## XAML + code usage

- XAML `TranslationSource` indexer + `PropertyChanged`, `LanguageChanged`.
- `T.Get(key,args)`, `TranslationSource.Get`, `string.Format`. `T.Get("Common.Error",ex.Message)`.
- `ServiceErrors`, `Localization`, `AppLogger`. `ServiceErrors.Format`.
- `AppLanguages`, `SettingsView` language selection. `SettingsCatalog`.
- Hard-coded user-facing strings in verified `SettingsView.AddSource*`, `More*`,
  `M3u`, etc. may not be translated; don't infer. Comments in source not UI text.
- Some user-facing output in `StalkerPortalClient` / `StalkerVodSource` /
  `MpvPlaybackError` are language-neutral codes; other verified provider errors
  are raw runtime strings; final UI uses `ServiceErrors` / `LocalizePlaybackError`
  where implemented. No claim all provider messages localized. No claim MPV
  `Language` setting changes media tracks unless verified. `AudioTrack`,
  `SubtitleTrack` are media tracks, not UI locale.
- No generated `AssemblyInfo`, `Resources.Designer`, `Strings.Designer`
  claims; actual project uses `ResourceManager`, not generated designer claims.

## Source attribution + GPL-3

`THIRD_PARTY_NOTICES.md`, section **OwnTV_Core localized strings (F6)**. Source
OwnTV_Core repository `ahXN00/OwnTV_Core`, tag `core-1.0.72`, commit
`2f5ff5368fd9218511a7632f44a3a97847aca359`, GPL-3.0, license link pinned tag.
Android source resources under `core/src/main/res/values-*/`, files `strings.xml`,
`strings_content.xml`, `strings_features.xml`, `strings_player.xml`,
`strings_settings.xml`, `strings_setup.xml`. Satellite `.resx` values matched
by EN-US source value, Android `%s` / `%1$s` placeholders converted to `{0}`;
keys without Core match keep EN-US through `ResourceManager` fallback in source
comment. **Fallback discrepancy:** `TranslationSource` verified fallback query
is Portuguese then key; `ResourceManager` neutral English can serve if called;
repository comment says keys without Core match keep EN-US, actual resource
content can't be verified from `TranslationSource`.** No upstream source file
vendored; no claim complete retranslation. **GPL-3 attribution** retained.
No actual upstream translation values reproduced. `GPL-3 Attribution`.
App-wide original assets + native attribution separate. No secrets.

## Persistence

SQLite `settings`, `SqliteLanguageSettingsStore`, `LanguageSettings`; no separate
language table. `SqliteGeneralSettings` separate. `AppPaths`, `DataRoot`.
Persisted UI language per install/profile? Source `LanguageSettings` shown;
`Profiles` per-profile language not claimed. `SaveLanguageAsync`. No claim
language syncs through `F2BackupFacts`, local sync, `.own`, unless verified.
No claim OS culture persisted. No claim source content / provider names are
localized. No secrets. `CatalogWriter.UniqueNameAsync`, `Sem categoria`,
`Movies`, `Series`, `CategoryName`, provider names are not claimed translated.
Category `Sem categoria`, `Movies`, `Series`, `All`, `Favorites`, `History`
verified fallbacks; UI labels `TranslationSource`. No claim provider category
names are translated.

## Errors + cancellation

`ArgumentException`, `ArgumentNullException`, `InvalidOperationException`,
`CultureNotFoundException`, `FormatException`, `SqliteException`. Invalid
culture `AppLanguages.Normalize`. `string.Format` argument mismatch; resource
lookup returns key; `ResourceManager` can throw `MissingManifestResourceException`
not claimed swallowed. `SaveLanguageAsync` DB failure. `TranslationSource`
property change handlers exceptions aren't claimed globally swallowed.
Operation `CancellationToken` for `SaveLanguageAsync`; no translation download
cancellation needed; runtime `.resx` resources local. `AppLogger`. No claim
user content restrictions affect translation resource lookup. No secrets.
`App.OnDispatcherUnhandledException`, `OnUnobservedTaskException`. No rendered
test. No claim right-to-left. No claim accessibility localization. No claim
24-hour / numeric formatting unless verified per call. No claim dynamic strings
are translated. No claim `TranslationSource` is thread-safe beyond verified
culture / property operations; no lock shown.

## Tests

`LanguageSettingsTests`, `SqliteLanguageSettingsStore`, `AppLanguages` linked
into `OwnTV.Core.Tests`, `AppLanguages` tests, `F8RolloutTests`, `F6` test
references, `DesktopContractTests`. `OwnTV.Core.Tests` `THIRD_PARTY_NOTICES`
F6 attribution test; `F8RolloutTests` checks notices + readme, not translation
quality. Full suite result in Build and Testing. No claim all translation keys /
placeholder conversions / culture layouts / rendered resources tested. No test
name invented. No rendered localization test.

## Upstream comparison

| Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|
| OwnTV_Core resources, `values-*`, `strings_*.xml`, translation catalog; GPL-3; tag `core-1.0.72`. | 26 languages in Mobile README; Jetpack Compose + Core resource strings; `stringResource`, `R`; `localeFilters`; `Weblate`; `AppLanguages`. | C# `.resx`, `ResourceManager`, `TranslationSource`, `AppLanguages`, satellite `Strings.*`, `SetCulture`. | Partially verified | No claim 26; no claim full key / layout / format parity; fallback query Portuguese in Windows. | Key diff + rendered language + placeholder test. |
| `EpgMatchResolver`, `Match`, `Match EPG`, `Auto-match` strings. | Mobile matching / review strings. | No auto match verified in Windows. | Partially verified | Windows doesn't expose Core matching strings unless resource keys exist; no runtime feature implied. | Feature first, then localization. |

## Known limitations

- No claim all hard-coded strings, generated titles, provider content, log
  messages, provider errors, product name, source names, or category names are
  localized. No claim right-to-left. No claim complete 26-language parity.
- No claim `Ensure English` fallback; actual first fallback resource query is
  Portuguese. `ResourceManager` neutral English behavior must not be confused
  with `TranslationSource` explicit fallback.
- No claim repository comment “Keys without Core match keep EN-US” is proven
  by `TranslationSource`; it's `THIRD_PARTY_NOTICES` source comment about
  satellite content. Actual resource key fallback current→Portuguese→key was
  read in `TranslationSource`.
- No actual translation values were reproduced, no spelling / terminology /
  formatting review, no rendered check. No real language-pack download.
- No claim profile-specific language, cloud sync, OS locale override, dynamic
  translation, accessibility. No ADR.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for resource loading / culture / persistence / attribution; Partially
  verified for translation coverage.
- `src/OwnTV.Desktop.App/Localization/{TranslationSource,AppLanguages,ServiceErrors}.cs`.
- `src/OwnTV.Desktop.App/Resources/Strings.resx`; `Strings.en-US.resx`;
  `Strings.*.resx` satellites; `Resources/Brand`; `Resources/Fonts`.
- `src/OwnTV.Desktop.App/Views/*`; `App.xaml`; `App.xaml.cs`; `MainWindow*`;
  `SettingsView*`; `PlayerView*`; `GuideView*`. `MainWindow.OnLanguageChanged`.
- `src/OwnTV.Infrastructure.Storage/SqliteLanguageSettingsStore.cs`; `Migrations.cs`.
- `src/OwnTV.Desktop.App/AppServices.cs`; `AppServices.SaveLanguageAsync`.
- `THIRD_PARTY_NOTICES.md`, `README.md`, `Directory.Build.props`.
- `GPL-3 Attribution`; `Upstream References`.
- **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `core/src/main/res/values-*/`, `strings.xml`, `strings_content.xml`, `strings_features.xml`, `strings_player.xml`, `strings_settings.xml`, `strings_setup.xml`, `tools/i18n`, `LICENSE`.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `README.md`, `app/build.gradle.kts`, `tools/i18n`, `app/src/main`, `gradle/libs.versions.toml`, `LICENSE`.

# Playback and EPG

## Purpose

Document verified Windows playback, libmpv, stream resolution, live / VOD,
subtitles / audio, speed, catch-up, external player, DRM refusal, EPG sources,
schedule ingestion, cache, matching, guide query, source refresh, error
handling, cancellation, tests, upstream comparison, and limitations at
OwnTV.Windows commit `218de57d3ce244249932bf09d3dd0048e02dea30`, version `0.3.3`.

## Playback overview

### Entry points

- Live `MainWindow.OpenChannelAsync`; `LiveView`; `GuideView`; `SportsView`;
  `MainWindow.OnGuideChannelRequested`, `OnLiveChannelRequested`;
  `MainWindow.OnGuideCatchup`.
- `PlayerView.PlayAsync`, `PlayerView.PlayVodAsync`, `PlayerView.PlayCoreAsync`,
  `PlayerView.StartPlaybackAsync`, `PlayerView.StartPlaybackCoreAsync`,
  `PlayerView.TryStartPlayback`, `PlayerView.OnHostCreated`. `PlayerView` in-window
  `UserControl`; `MpvHost`; WPF transparent `Popup` `PlayerOverlay`; native
  child `HWND`. Fullscreen + window mechanics. `PlayerView.Close`;
  `MainWindow.Navigate`, `OnPlayerBack`, `_returnView`.
- VOD `MoviesView`; `MoviesView.PlayEpisodeAsync`, `PlayVodAsync`;
  `MainWindow.OnVodPlaybackRequested`, `OpenVodPlaybackAsync`, `PlayVodTileAsync`.
  `PlayerView.PlayVodAsync`, `VodPlaybackSnapshot`, `VodProgress`.
- `PlaybackRequest`, `PlaybackState`, `PlaybackCapabilities`, `PlayerSettings`,
  `ResolvedPlayback`, `PlaybackRequest`, `IPlaybackService`, `IPlaybackUrlResolver`,
  `IVodPlaybackResolver`. `PlaybackRequest.Url`, `UserAgent`, `Referer`,
  `StartPositionSeconds`, `Title`, `IsLive`, `HttpProxy`, `Speed`, `DrmScheme`,
  `TmdbId`, `Season`, `Episode`. `TmdbId`, `Season`, `Episode` in request are
  not claimed passed by `PlayerView.StartPlaybackCoreAsync`; shown construction
  only fills verified fields. `SkipSegment`, `SkipKind`, `StreamInfo`.
- `PlaybackCapabilities.Engine="mpv"`, `SupportsSpeed`, `SupportsSkipSegments`,
  `SupportsTimeshift`, `SupportsDrm=false`, `SupportsSubtitleTiming`.
  No `ExoPlayer`, `MediaFoundation`, `WinRT`, `libvlc`, `FFmpeg` second engine;
  no verified second in-app playback path.

### `MpvPlayer`

`MpvPlayer`, `MpvNative`, `MpvHandle`, `MpvLibrary.DllName="mpv-2"`, `MpvHost`.
On first open `EnsureCreated`, `wid`, `vo=gpu`, `gpu-context=d3d11`, `hwdec=auto-safe`,
`force-window=yes`, `idle=yes`, `input-default-bindings=no`, `input-vo-keyboard=no`;
`ApplyStartupSettings`, `ApplyRuntimeSettings`, `ApplyLadderOptions`; `LoadCurrent`.
`SetOption`, `SetProperty`, `Check`, `Command`. On reopen `wid`, startup
settings. `StopAsync`, `SetPausedAsync`, `SeekAsync`, `SeekToAsync`,
`SetVolumeAsync`, `SetSpeedAsync`,
`SetSkipSegmentsAsync`, `SetSubtitleDelayAsync`, `SetSubtitleTrackAsync`,
`GetSubtitleTracksAsync`, `SetMutedAsync`, `SetSubtitlesAsync`, `ApplySettingsAsync`.
`PlaybackState`. No raw mpv input bindings; WPF overlay owns interaction.
`HostHandle`, `MpvHost.BuildWindowCore`, `DestroyWindowCore`, child `STATIC`
window `CreateWindowEx`, `ShowWindow`, `GetClientRect`. `mpv-2.dll`, `CopyToOutputDirectory`;
native build pinned + SHA256 verified in repo docs; no claim binary tested
for content itself.

### `PlayerView` runtime

Verified fields include `_playerSettings`, `_playerGeneral`, `_volume`, `_muted`,
`_subtitles`, `_subtitleTrack`, `_subtitleDelayMs`, `_speed`, `_aspect`,
`_brightness`, `_autoplay`, `_resume`, `_persistChoices`, `_gestures`,
`_seekStep`, `_volumeStep`, `_playbackGeneration`, `_idleTimer`, `_startTimer`,
`_hintTimer`, `_mouseHook`, `_mouseProc`, `_fullscreen`, `_previousWindowStyle`,
`_previousWindowState`, `_hostWindow`, `_playback`, `_channel`, `_vodMode`,
`_vodItemKey`, `_vodStartSeconds`, `_vodProgress`, `_vodNext`,
`_reconnectPolicy`, `_reconnecting`, `_needsFresh`, `_stopped`, `_started`,
`_starting`, `_paused`, `_userPaused`, `_active`. `ReadPlayerSettings`;
`PlayerSettings`. Keyboard + mouse; low-level mouse hook; volume / brightness
gestures; seek / scrub; fullscreen; overlay idle. `Dispatcher`. VOD progress
`ReportVodProgress`, `VodPlaybackSnapshot`, `AutoReloadAsync`, `EndReached`.

## `MpvPlayer` formatting + settings verified

`PlayerSettings` fields `Aspect`, `ZoomPercent`, `BrightnessPercent`, `Fps`,
`PreferSdr`, `AudioTrack`, `Passthrough`, `VolumeBoost`, `SubtitleTrack`,
`SubtitleSizePercent`, `SubtitleFont`, `SubtitleColor`, `SubtitlePosition`,
`SubtitleBackgroundPercent`, `Volume`, `LatencyProfile`, `LiveLatency`,
`LiveCustomSecs`, `LivePrerollSecs`, `Speed`, `SubtitlePositionAnchor`,
`SubtitleOpacityPercent`. Defaults in `PlayerSettings.Default`. `PlaybackSpeed`;
`SubtitleStyle`; `LiveBufferPolicy`; `LiveReconnectPolicy`; `DrmPolicy`.
Aspect + framing + zoom; subtitle track / size / font / color / position /
background / opacity; subtitle delay; audio track / passthrough / boost;
volume `0..200` in `MpvPlayer.SetVolumeAsync`, UI max `130` or `200`;
speed `PlaybackSpeed.Clamp`. Live buffer + reconnect policy; `MpvStartRung`.
No claim all persisted settings map one-to-one to mpv without verified
`ApplyRuntimeSettings` inspection. No claim `Fps=0` forces frame rate unless
mpv property set in verified code. No claim `PreferSdr`, `Passthrough`, `Fps`
are rendered-tested.

## Playback start + fallbacks

```mermaid
flowchart TD
    Play[PlayAsync / PlayVodAsync] --> Resolve[Resolve URL if _needsFresh]
    Resolve --> External{ShouldUseExternalPlayer}
    External -->|yes| Launch[LaunchExternalPlayer]
    External -->|no| Apply[ApplySettingsAsync + LoadSkipSegmentsAsync]
    Apply --> Open[MpvPlayer.OpenAsync PlaybackRequest]
    Open --> Drm{DrmPolicy.IsUnsupported}
    Drm -->|non-None scheme| Refuse[Stop current + drm.unsupported]
    Drm -->|None| Init[EnsureCreated + LoadCurrent]
    Init --> Events[MpvNative event loop + PublishState]
    Events --> Failed{Local start failure?}
    Failed -->|yes| Ladder[MpvStartLadder next rung]
    Failed -->|provider/network/no-data| Error[Report error; no network retry]
    Failed -->|no| Playing[Playing + EPG + progress]
```

### `MpvStartLadder`

Verified `MpvStartRung.Default`, `TolerantDemux`, `SoftwareDecoder`,
`ReducedBuffers`; `Plan`, `Next`, `IsLocalStartFailure`, `OptionsFor`, `Label`.
- `TolerantDemux`: `demuxer-lavf-o`, `ffflags=+ignerr`.
- `SoftwareDecoder`: `hwdec=no`.
- `ReducedBuffers`: `cache=yes`, `cache-secs=1`, `demuxer-readahead-secs=1`.
- `Default`: normal `vo` / `hwdec` / buffers.
- `IsLocalStartFailure`: false for `MpvPlaybackError.Network`, `Read`, `NoData`;
  true other known / unknown local failures, false null. **Not network retries;
  no URL rewrites; no provider refusal retries.** `MpvPlaybackError`, `MpvStartRung`.
- `MpvPlaybackError` maps verified numeric mpv errors to `Open`, `Read`, `Format`,
  `Load`, `NoVideo`, `NoData`, `Network`, `Unsupported`, `MpvPrefix`; unmapped
  numeric errors use `MpvPrefix + error`. `MpvUnavailableException`,
  `MpvPlayer.MpvUnavailableException.Code`.
- `PlayerView.LocalizePlaybackError`; `ShowError`; `AppLogger`. No fallback
  unprotected for DRM. No second engine. External player isn't automatic
  fallback; it launches only `ShouldUseExternalPlayer` + `LaunchExternalPlayer`.

### Live reconnect

`LiveReconnectPolicy`, `MaxAttempts=8`, `Budget=2min`, `HealthyAfter=60s`,
`NoticeAfter=10s`, `DelaysMs` `1500`, `3000`, `6000`, `10000`, `15000`,
`NoteFailure`, `NotePlaying`, `NoticeDue`, `Reset`. `PlayerView.ReconnectAsync`;
`_reconnecting`; `_needsFresh`; `_refresh`; `_playback`; `_playbackGeneration`.
Fresh `ResolvedPlayback` re-requested; Stalker single-use token recreated;
network reconnect not claimed to reconnect M3U / Xtream provider with extra
auth beyond original resolved URL. `GoLiveAsync`. VOD uses
`AutoReloadAsync`, not live reconnect. `EndReached`, `StopAsync`.
No claim OS network restoration. `LiveReconnectPolicyTests`, `LiveBufferPolicyTests`.

### External player

`ShouldUseExternalPlayer`, `LaunchExternalPlayer`; `external_player_path`,
`external_player_formats`, `File.Exists`, extension `|`; `ProcessStartInfo`,
`UseShellExecute=false`, `ArgumentList.Add(url)`, `Process.Start`. Stops current
native host view according caller? `LaunchExternalPlayer` `_host.SetVisible(false)`,
`_started=false`, `_stopped=true`. No `MpvPlayer.StopAsync` call shown in
`LaunchExternalPlayer`. `external_player_formats` blank → all formats when
executable exists; otherwise extension matching. Only URL passed. No UA /
Referer / proxy / DRM key / headers; no claim external player shares progress.
Failure logged + shown. No claim protected URL can't reach external player.
**Important:** `PlayerView.StartPlaybackCoreAsync` checks external player before
calling `MpvPlayer.OpenAsync`; `MpvPlayer`'s DRM refusal would not run if
external launch happens. Therefore verified current code would hand a URL to
external player before in-app DRM refusal unless caller filters earlier;
`DrmScheme` isn't checked in `ShouldUseExternalPlayer`. No unprotected in-app
fallback claim doesn't mean external player can't receive a protected URL in
inspected order. This discrepancy must not be "fixed" without a separate change;
document actual. No application source changed for this Wiki.

## DRM

`DrmScheme.None`, `Widevine`, `ClearKey`, `PlayReady`, `FairPlay`, `Unknown`.
`DrmPolicy.FromKodiProperty`, `LicenseTypeProperty=license_type`,
`LicenseKeyProperty=license_key`, `DrmPolicy.Name`, `Parse`, `ParseScheme`,
`UnsupportedErrorCode="drm.unsupported"`, `IsUnsupported`. `M3uPlaylistParser`
retains only scheme from Kodi `license_type`, ignores key ids / `license_key`.
No key material, licence URLs, content keys; no `ContentDecryptionModule`; no
verified protected stream playback. `DrmPolicy.IsUnsupported(scheme)` returns
true for every `DrmScheme` other than `None`, but `MpvPlayer.OpenAsync` first
applies `DrmPolicy.Parse(request.DrmScheme)`. `MpvPlayer` stops current output,
sets `_error=DrmPolicy.UnsupportedErrorCode`, returns without `LoadCurrent` only
when `Parse` returns a non-`None` scheme. `PlaybackCapabilities.SupportsDrm=false`.
`RecordingEngine` applies `DrmPolicy.IsUnsupported(DrmPolicy.Parse(...))`. No
DRM workaround.

**Verified scheme-handling discrepancy:** `DrmPolicy.Name(DrmScheme.Unknown)`
returns `DRM`, but `DrmPolicy.Parse("DRM")` returns `DrmScheme.None`. The shown
`M3uPlaylistParser` uses `DrmPolicy.Name`, and for explicitly declared but
unrecognized Kodi `license_type`, `DrmPolicy.FromKodiProperty` returns a
`DrmDeclaration` whose `Scheme` is `DrmScheme.Unknown`; the emitted `DRM` value
therefore wouldn't trigger the `MpvPlayer` refusal in verified source order. Recognized non-`None` scheme
names `Widevine`, `ClearKey`, `PlayReady`, `FairPlay`, and `Unknown` parse to
unsupported schemes. No real DRM stream test; no change made. Known
external-player discrepancy above applies separately.

## EPG overview

### Core model

`Programme`, `ChannelKey`, `StartUtc`, `EndUtc`, `Title`, `Description`,
`CatchupUrl`, `SourceId`. `EpgBatch`, `FetchedAtUtc`. `EpgRequest`, `EpgFetchProgress`.
`GuideWindow`, `SlotMinutes`, `ChannelKeys`, `FromUtc`, `ToUtc`. `GuideChannel`,
`Category`, `Channel`, `EpgKey`, `ChannelId`, `Source`, `SourceId`.
`EpgFeed`, app `EpgFeeds`, `SqliteEpgFeedStore`, `EpgPriority`, `FeedDedupe`,
`EpgSyncStatus`. Timestamps
UTC; `Programme` start/end; `SqliteEpgStore` Unix ms. `ChannelKey` matching
`Channel.Id.NativeId` prefix before `#`. `Channel.EpgChannelId`, `EpgChannelId`,
`native_id`, `xmltv_id`, `ChannelMap`. No assumed global EPG key case unless
source normalizes; XMLTV lowercased; Xtream / Stalker provider key case preserved
in verified paths. Programme `SourceId` provenance. `EpgSourceId`. `Programme`
fields don't prove `CatchupUrl` always populated.

### Source EPG + standalone feeds

| EPG kind | Windows source | Fetch operation | Output | Configuration | Errors |
|---|---|---|---|---|---|
| Xtream | `AppServices.RefreshXtreamEpgAsync`, `XtreamClient`. | `get_short_epg`, `get_simple_data_table`, `ShortEpgAsync`, `ScheduleAsync`, `XtreamScheduleEntry`. | `Programme`, `CatchupUrl`, `ArchiveGuidePlan`, `SqliteEpgStore`. | `Url`, `Username`, `Password`, `CatchupPreferHls`, `CatchupDays`, `ServerTimeZone`, `EpgEnabled`, `EpgRefreshHours`, `EpgUseLogos`, `SourceId`. | `InvalidOperationException`, `HttpRequestException`, `OperationCanceledException`; source `Failed`, rethrow; optional archive inner catch; no false success. |
| Stalker | `StalkerEpgSource`, `StalkerEpgParser`, `AppServices`. | `get_epg_info`, `BuildBulkEpgUri`, `BuildEpgUri`, `get_profile`, optional; `StalkerEpgSource`. | `Programme`, `ChannelMap`, `reverseMap`, `forwardMap`, `Filter`, `EpgPriority`. | `StalkerEpgOptions`, `Mac`, `SerialNumber`, `DeviceId`, `DeviceId2`, `Signature`, `Login`, `Password`, `UserAgent`, `Referer`, `ChannelMap`, `StreamTemplate`, per-portal MAC; source overrides. | `StalkerEpgMappingException`, all-failed `InvalidOperationException`, partial `warnings`, `DisabledNoChannels`, `Failed`; cancellation. |
| Standalone XMLTV | `XmltvEpgSource`, `EpgFeed`, `SqliteEpgFeedStore`, `AppServices.RefreshEpgFeedAsync`. | HTTP GET + `XmlReader`, `programme`, `ParseStamp`, `title`, `desc`, `start`, `stop`, `channel`. | `Programme`, `EpgBatch`, `epg_programmes` `epg_source_id=feed.Id`. | `EpgFeed.Url`, `Name`, `UserAgent`, `SourceId`, `LastSyncAtMs`, `LastError`; persisted `epg_feeds.sort_order`; `epg.feed_refresh_hours`. | `EnsureSuccessStatusCode`, `XmlException`, `OperationCanceledException`, `LastError`, rethrow; `MarkError`, `MarkAsync`. |
| M3U XMLTV hints | `M3uPlaylistParser.ParseHeader`, `M3uPlaylistImporter`, `RegisterEpgFeedsAsync`. | M3U header `url-tvg` / `x-tvg-url`. | `EpgFeed`, source-linked feed; XMLTV handled separately. | `EpgFeed.Url`, `UserAgent`, `SourceId`; `EpgUrl`. | M3U catalog import can succeed independently; EPG registration error separate; no claim `RefreshEpgAsync(sourceId=m3u)`. |

### XMLTV details

`XmltvEpgSource`, `XmlReaderSettings.DtdProcessing.Ignore`, `XmlResolver=null`,
`IgnoreComments`, `IgnoreWhitespace`, `DtdProcessing`, `Async`. Only `programme`
elements; `title`, `desc`, `start`, `stop`, `channel`. `ParseStamp` accepts
XMLTV `yyyyMMddHHmmss` + offsets / `Z`-style verified fallback, converts UTC;
invalid `start` / `stop`, `stop<=start`, blank channel / title skipped.
`FeedDedupe`; `EpgPriority`. No `<channel>` matching read; no `<icon>`;
no `<category>`, `<episode-num>`, `<rating>`, `<language>`, `<sub-title>`,
no per-programme `catchup`, `catchup-url`, `CatchupUrl`; no XMLTV schedule
rewriting. No claim auto match. Channel key lowercased; `channel` trim;
`title` / `desc`. No `DTD`; `XmlResolver=null`. No private XML content.
Standalone feed source id positive / negative synthetic according `EpgFeed`;
`SqliteEpgFeedStore`, `EpgFeed.Id`, `SourceId`. Feed order persisted
`epg_feeds.sort_order`; `SqliteEpgFeedStore.MoveAsync`.
`EpgPriority` highest-ranked feed fills gaps / removes overlaps according
verified implementation. `FeedDedupe` duplicate per feed. `SqliteProgrammeQuery`
uses `EpgFeeds.ListAsync` + `EpgPriority.Resolve`, where `EpgFeeds` is the app
`IEpgFeedStore`; SQLite returns feeds ordered by `epg_feeds.sort_order`. No claim
feed source filters restrict channel keys except keys requested + feed `SourceId`.
M3U `url-tvg` registration and `EpgFeed` shared by playlist lifecycle +
`RemoveBySourceAsync`.

### Xtream EPG details

`RefreshXtreamEpgAsync`, `RefreshEpgAsync`. `streams`, `key`, `streamId`, `native`.
`native.StartsWith("xtream:")`, `key + "#xtream:"`. `allowed`. `ShortEpg`.
`filter stop <= from`, `start >= to`. `CatchupUrl.ForXtream`, `XtreamUrl.Timeshift`,
`XtreamUrl.TimeshiftPhpAlternate`, `source.CatchupPreferHls`. `Programme.CatchupUrl`.
`ArchiveGuidePlan`; `ScheduleAsync`, `ArchiveGuidePlan.StoreId`,
`ArchiveGuidePlan.WindowStart`, `ArchiveGuidePlan.ToStore`, `RefetchMs=6h`,
`RetryMs=30m`, `DefaultCatchupDays=7`, `StoreBase`. `Programme.SourceId`.
`ArchiveGuidePlan.ToStore` only archived + complete + non-overlap + title;
`ArchiveGuidePlan.Due`, `FailedAt`. `ArchiveGuidePlan.Changed` exists but not
claimed called in inspected Windows AppServices. `Source.CatchupDays`.
`EpgStore.ApplyAsync`. `Sources.RecordEpgSyncAsync`. `ApplyEpgLogosAsync`
for Stalker only. `SqliteSourceRepository.UpdateEpgLogosAsync`.
No Xtream `Xmltv` registration shown. `XtreamUrl.Xmltv` exists; no verified
caller. `XtreamServerTimeZone`. `XtreamServerTimeZone.ToTimeZone`. No claim
server schedule is full history backup beyond `ArchiveGuidePlan` verified.

### Stalker EPG details

`StalkerEpgSource`; `StalkerEpgParser`. `Programme.CatchupUrl`, `CatchupType`,
`CatchupSource`, `CatchupCorrectionMin`, `Channel.Catchup` are distinct.
`StalkerEpgParser` reads `Programme.CatchupUrl`. XMLTV checks `catchup`,
`catchup-url`, `url`, `properties.url`; JSON checks `catchup`, `catchup_url`,
`url`. `StalkerEpgTests.Parser_ReadsProgrammesAndCatchupVariants`. It isn't
claimed always populated. `CatchupType`, `CatchupSource`, `CatchupCorrectionMin`
are `Channel`, not `Programme`, fields; shown Stalker importer doesn't populate
`Channel.Catchup*`. `GuideView` checks `Programme.CatchupUrl`; in-player
`CatchupResolver` checks `Channel.Catchup`. `StalkerEpgMappingException`, `EpgStatus`.
`Sources.SaveEpgConfigAsync` + `SetEpgStatusAsync`; `ApplyEpgLogosAsync`.
`RefreshDueEpgSourcesAsync`. `StalkerEpgOptions`. No auto match verified.

## Scheduling + retention

### Refresh

`App.OnStartup` calls `RefreshDueEpgSourcesAsync`. `Sources.ListAsync`;
`Source.EpgEnabled`, `Source.Kind`, `EpgStatus.Connecting`, `EpgLastSyncUtc`,
`EpgRefreshHours`, `EpgRefreshHours clamp 1..720`, `TimeSpan.FromHours`,
`RefreshEpgAsync`, `fromUtc=now`, `toUtc=null`. Known kinds Xtream + Stalker.
Standalone `RefreshDueEpgFeedsAsync`, `EpgFeeds.ListAsync`, `LastSyncAtMs`,
`epg.feed_refresh_hours clamp 1..720`, `RefreshEpgFeedAsync`. `CatalogChanged`;
`EpgChanged`. **No recurring scheduler in inspected `App.OnStartup`; app
comments call one-shot refresh at startup.** `DispatcherTimer` in `GuideView`
refresh? `_searchTimer`, `_wheelTimer`; `_refreshCts`; `DispatcherTimer`
`GuideView` has no verified automatic EPG refresh timer. `MainWindow`
`_clockTimer` only clock. `Manual` refresh `GuideView.OnRefresh`
requires matching Stalker source in verified button handler; per-source
`SettingsView` calls `RefreshEpgAsync`. Source EPG refresh can be triggered
manually where caller. No verified recurring in-process EPG scheduler.

### Retention + cache

`SqliteEpgStore.RetentionMs=7 days`, `DELETE FROM epg_programmes WHERE end_ms <
now-retention`, `SqliteEpgStore.ApplyAsync`. Upsert `fetched_at_ms`; newest
fetched wins. `SqliteEpgStore.LastUpdatedAsync`, `EpgSettings`, `SqliteEpgStore`.
No guarantee old catch-up archive retained. `EpgPriority`. `CacheManagement`.
Source EPG `epg_programmes` shared; per-source `epg_source_id`. Feeds can
merge + reprioritize. `SqliteEpgFeedStore.MergeJsonAsync`, `EpgFeedMerger`.
Programme query seven-day retention doesn't prove provider archive availability.
`SqliteEpgStore` doesn't separately prune `epg_programmes` by `epg_source_id`
on every query; source / feed removal does explicitly. No full cache invalidation
claim.

## Guide + Now / Next

### `GuideView`

`GuideView`; `GuideRow`, `GuideCell`, `GuideGroup`, `GuideChannel`, `GuideRequest`,
`GuideWindow`. `RefreshAsync`, `LoadAsync`, `ComputeWindow`, `_windowStart`,
`_windowEnd`, `_dayOffset -7..14`, `DayPicker`, `Yesterday`, `Today`, `Tomorrow`,
`SetDay`, `OnDayChanged`, `OnNow`. `_minuteWidth`, `GuideRowHeight`, `GuideCellHeight`,
`_tick=30m`, `SlotMinutes` Core field not applied claim. `_category`,
`CategoryChoice`, `Categories`, `OnCategoryChanged`, `SearchBox`, `_searchTimer`
250ms, `OnSearchTimerTick`, `HideWithoutEpgCheck`, `HideGuideChannelsWithoutEpg`.
`ShowDetails`, `DetailTitle`, `DetailMeta`, `DetailDescription`, `CatchupButton`.
`CatchupRequested`, `ChannelRequested`, `OnWatchChannel`, `OnWatchCatchup`,
`OnCellClick`, `OnCloseDetails`, `ChooseChannel`. `_lastUpdated`, `EpgStore.LastUpdatedAsync`.
`EpgStatus`. `Programme.Title`, `Description`, `StartUtc`, `EndUtc`, `CatchupUrl`.
Programme cells + gaps; now line; `Programme` filtering. `CategoryVisibility`,
`SqliteChannelQuery`, `KidsChannelQuery`. `GuideChannel`. `MainWindow`. No claim
all Mobile Guide shapes (On Now / Timeline / Grid, day chips, profile scope,
matching) are implemented; upstream Mobile verified but Windows Guide is grid.
Actual `GuideView` source uses `DayOffset` + `DayPicker`, not `DayChips` unless
XAML provides. No invented `DayChips`. No rendered test.

### `PlayerView` Now / Next

`LoadEpgAsync`; `SqliteProgrammeQuery.StreamAsync`, `GuideWindow([key],from,from+3h)`,
`from=now-10m`, `Current`, `Next`, `Programme`, `Progress`. `Current` condition
`StartUtc <= now < EndUtc`; `Next` `StartUtc > now`, ordered; `ChannelKey`.
`NowTitleText`, `NextTitleText`, `NowTimeText`, `NextTimeText`, `NowProgress`.
No claim `NowProgress` uses `Programme` source feed priority unless query
`EpgPriority`; `SqliteProgrammeQuery.StreamAsync` returns raw rows; `ListAsync`
applies `EpgPriority`. **`PlayerView.LoadEpgAsync` uses `StreamAsync`, so it
doesn't call `EpgPriority.Resolve`.** `Programme` now/next from raw cached
feeds; no full auto matching. `Catchup`. `Programme`. No claim currently
programme `Description` shown in `PlayerView`; Guide shows description.

## Catch-up and timeshift

### Availability

`PlayerView.UpdateCatchupAvailabilityAsync`, `CatchupButton`, `RewindButton`,
`ForwardButton`. Enabled if not VOD + `_channel.Catchup || Source.CatchupDays > 0
|| Source.Kind=="xtream"`. **This only enables controls; `PlayCatchupAsync`
still requires `CatchupResolver.Resolve` output.** `GuideView.CatchupButton`
enabled `guide_catchup` + `Programme.CatchupUrl`. `Channel.Catchup`, `Source`,
`Source.CatchupDays`, `Channel.CatchupDays`. `CatchupResolver`. No claim provider
archive exists. `GuideView.OnWatchCatchup`, `MainWindow.OnGuideCatchup`,
`GuideView.CatchupRequested`. `Catchup` `Programme.CatchupUrl` generated per
provider / XMLTV fields. No claim `GuideView` catch-up uses `CatchupResolver`
for provider-generated `CatchupUrl`; Guide handler plays already stored URL.
In-player catch-up uses `CatchupResolver`. `OnGuideCatchup` uses `PlayAsync`
not `PlayCatchupAsync`, no source UA / Referer in shown handler.

### `CatchupResolver`

`CatchupResolver.Resolve`, `ICatchupResolver`, `Channel.Catchup`, `Programme`,
`Source`. Requires `Channel.Catchup`, nonblank `Programme.Title`. `Source` kind
Xtream + `Source.Url`, `Source.Username`, `Source.Password`. `XtreamAccount`;
`CatchupUrl.ForXtream`, `CatchupUrl.TimeshiftPhpAlternate`, `XtreamUrl.Timeshift`.
`CatchupUrl.ForM3u`, `CatchupType`, `CatchupSource`, `CatchupCorrectionMin`,
`Source.ServerTimeZone`, `XtreamServerTimeZone.ToTimeZone`, `TimeZoneInfo.Utc`,
`TimeZoneInfo.Local`, `TimeZoneInfo.ConvertTime`, `Source.CatchupPreferHls`.
`Programme.StartUtc`, `Programme.EndUtc`, `Programme.CatchupUrl`, `CatchupUrl`.
`Channel.StreamUrl`, `Channel.CatchupType`, `Channel.CatchupSource`,
`Channel.Id`, `Channel.Id.NativeId`, `LiveId`. Xtream
`native` `xtream:` removed; `native_id` key `#` removed.
No `Programme.CatchupUrl` requirement for `CatchupResolver` generated output;
it uses `Programme` start/end + channel fields. No claim `CatchupResolver`
uses `Channel.CatchupDays`, because it doesn't in shown code. Source `CatchupDays`
is checked by PlayerView availability, not `CatchupResolver`. `Source` for
Stalker + M3U if `Channel.Catchup=true`, no `Source.Kind` restriction for
`CatchupUrl.ForM3u`. No generated Xtream catch-up for M3U `xc` / `xtream`
unless `CatchupSource` conditions allow `XtreamStyle`, which requires matching
Xtream live URL shape. No invented `timeshift` URL for Stalker.

### Jumps + output

`CatchupJumps`, `CatchupJumps.OptionsFor`, `CatchupJumps.InstantFor`, `Options`,
`OffsetSeconds`. `PlayerView.PlayCatchupAsync`, `StepTimeshiftAsync`,
`OnCatchup`, `OnTimeshiftBackward`, `OnTimeshiftForward`, `_timeshiftOffsetSeconds`.
`GuideWindow([key],now-7d,now+3h)`, finds current at `instant`, fallback current
at `now`, `Programme`. `_playback`, `ResolvedPlayback`, source `UserAgent`,
`Referer`. `_needsFresh=false`, `StartPlaybackCoreAsync`. `GoLiveAsync`.
`Catchup` output `PlaybackRequest.Url`, `IsLive`, `UserAgent`, `Referer`,
`HttpProxy`, `DrmScheme`. Catch-up `DrmScheme` `_channel.DrmScheme`, non-None
refused in MpvPlayer; external player order caveat above. No claim
catch-up is downloaded locally; provider returns stream. `SqliteEpgStore`
stores `CatchupUrl`. `CatchupDays`. `CatchupType`. `CatchupSource`. `M3U`
`Flussonic`,
`XtreamStyle`, `append`, `shift`, `timeshift`, `default`, `xc`, `xtream`, custom
template details in [M3U Integration](M3U-Integration.md).

## Persistence + profile + source effects

SQLite `epg_programmes`, `epg_feeds`, `sources`, `channels`, `settings`,
`sync_facts`, `vod_progress`, `watch_history`. `SqliteEpgStore`, `SqliteProgrammeQuery`,
`SqliteEpgFeedStore`, `SqliteEpgSettings`, `SqliteSourceRepository`, `SqliteChannelQuery`,
`SqliteVodQuery`. `epg.lastUpdatedMs`, per-source `epg.*`, `stalker.mac.*`.
No DRM key. `CatalogWriter`; `AppServices.DeleteSourceAsync`, `RemoveEpgFeedAsync`,
`RemoveProgrammesAsync`, `ClearChannelsAsync`. Per-profile doesn't affect shared
EPG cache in inspected source; EPG sync source global; profile filters query
channels. `KidsChannelQuery`, `CategoryVisibility`, `VodCategoryVisibility`
no for EPG unless called; `SqliteChannelQuery.ListEpgKeysAsync` uses category
filters + source sync + deleted; `KidsChannelQuery.ListEpgKeysAsync` doesn't
filter kids in shown implementation, but `ListGuideChannelsAsync` does.
**Known `KidsChannelQuery` nuance**; `GuideView` uses filtered
`ListGuideChannelsAsync`. No claim profile-specific EPG. No secrets.

## Error handling + cancellation

`OperationCanceledException`, `ArgumentException`, `ArgumentNullException`,
`InvalidOperationException`, `HttpRequestException`, `JsonException`, `XmlException`,
`SqliteException`. `PlayerView.ShowError`, `LocalizePlaybackError`, `AppLogger`,
`EpgFetchProgress`. `CancellationTokenSource`, `_epgLoad`, `_refreshCts`,
`_loadCts`, `_reload`. `GuideView.OnRefresh` cancel; `RefreshCancelled`;
`OperationCanceledException`; `CancellationToken.None` in `MainWindow.OpenChannelAsync`,
`CatchupResolver` no token. No cancellation-as-success. `CatalogChanged` /
`EpgChanged` emitted `finally` in verified EPG paths. Source EPG `Failed`;
standalone `LastError`. No claim last-good remains after retention; no claim
external provider request cancellation removes already-applied earlier batches
in Xtream `ApplyAsync` occurs only after loops; per-channel applied only at end.
XMLTV `ApplyAsync` after full XML read; failed feed leaves prior cache not
claimed removed. Playback catch-up errors shown; no stream validation at EPG
import. `MpvPlaybackError`. `MpvStartLadder`. No claim async void exceptions
all contained.

## Tests

- `EpgPersistenceTests`, `EpgBatchRoundTripPrunesOldRowsAndFiltersChannels`,
  `EpgSettingsRoundTripAndRejectInvalidUris`, `EpgSourceTests`, `EpgFeedSourceLinkTests`,
  `ProgrammeCacheKeepsNewestSyncAndTracksSourceProvenance`, `PerSourceConfigStatusLogosAndRegexFilteredKeys`.
- `StalkerEpgTests`, `StalkerPortalSourceTests`, `StalkerVodTests`, `StalkerCatalogImporterTests`.
- `XtreamCatalogImporterTests`, `XtreamClientTests`, `XtreamCatalogParserTests`,
  `XtreamSeriesLazyEpisodesTests`, `F2ContractTests`, `F8PlaybackMatrixTests`.
- `M3uPlaylistParserTests`, `M3uPhase3Tests`, `M3uVodTests`, `M3uReclassifiedLive`
  upstream test names not claimed Windows unless committed; `CatalogStorageTests`.
- `MpvStartLadderTests`, `LiveReconnectPolicyTests`, `LiveBufferPolicyTests`,
  `MpvPlaybackErrorTests`, `PlaybackSpeedTests`, `SubtitleStyleTests`,
  `DrmPolicyTests`, `F8PlaybackMatrixTests`, `TheIntroDbClientTests`.
- `MpvPlaybackErrorTests`, `MpvStreamInfoTests`. No rendered WPF, real mpv
  stream, real provider, real DRM, real EPG, external player, real-device test.
  Full automated suite actually passed in this task; total recorded in Build
  and Testing. No test name invented.

## Upstream comparison

| Behavior | Upstream Core `core-1.0.72` | Upstream Mobile verified SHA `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a` | Windows | Status | Known differences | Remaining work |
|---|---|---|---|---|---|---|
| Playback | `PlayerCore`, `Mpv`, `ExoPlayer`, `MpvStartLadder`, `PlaybackState`, `PlaybackRequest`, `DrmPolicy`, `Catchup`, `LiveReconnectPolicy`. | `PlayerScreen`, `PlayerSourcesSheet`, `PlayerControls`, `PlayerPreferences`, libmpv + ExoPlayer + `PlayerView`, `Skip`, `Catch-up`, `PiP`, `Multiview`, `Download`. | `MpvPlayer`, `PlayerView`, `MpvHost`, single mpv. | Partially verified | No second engine; no DRM; fewer player features; external player + `DrmScheme` ordering discrepancy; no rendered test. | Real stream test; explicitly decide external DRM guard if change. |
| EPG | `EpgSyncer`, `EpgSourceStore`, `Xmltv`, `StalkerEpgLoader`, `EpgPriority`, `EpgAutoMatcher`, `EpgMatcher`, `EpgRepository`, `EpgRetention`. | Mobile `Guide`, `EpgSources`, `Epg`, matching, review, counts, timezones; Core. | `Xtream`, `Stalker`, XMLTV, `SqliteEpg*`, `GuideView`, `PlayerView`. | Partially verified | No auto match verified; reduced XMLTV; scheduling differences; PlayerView uses `StreamAsync` not `EpgPriority`. | Auto matching + scheduler + real XMLTV. |
| Catch-up | `CatchupUrl`, `CatchupResolver`, `ArchiveGuidePlan`, `Catchup`, `Timeshift`, `CatchupJumps`, `Mpv/ExoPlayer`. | `Catch-up`, `Timeshift`, `Guide`, `Player`, `Prefer HLS`, catch-up timezone. | `CatchupResolver`, `CatchupUrl`, `ArchiveGuidePlan`, `PlayerView`, `GuideView`. | Partially verified | Source-kind + `Catchup*` population + `GuideView` / `PlayerView` path differences; external player nuance. | Real Xtream / Flussonic / Xtream-style / M3U / Stalker tests. |
| Live reconnect | `LiveReconnectPolicy`, network reconnect. | `LiveReconnect`, `Player` auto reconnect. | `LiveReconnectPolicy`, `_needsFresh`. | Partially verified | No OS network monitor verified; no ExoPlayer switch; `MpvStartLadder` local only. | Real network drop test. |
| EPG retention + priority | `EpgRetention`, `EpgPriority`, `Sqlite`, `EpgSourceOrder`. | Core. | `SqliteEpgStore` 7 days, `EpgPriority`, `epg_feeds.sort_order`. | Partially verified | No full retention + merge parity test. | Boundary test. |

## Known limitations

- No rendered WPF, real libmpv playback, provider, EPG, catch-up, DRM, external
  player, real-device, accessibility, or live-network test. Automated suite
  passed only; no test result invented.
- **No verified DRM-enabled playback.** Recognized non-`None` `DrmScheme`
  values are refused in in-app `MpvPlayer`; no key retention. But don't
  summarize every raw `DrmScheme != None` as guaranteed refusal. Verified
  scheme-handling discrepancy in [DRM](#drm): `DrmPolicy.Name(Unknown)` emits
  `DRM`, which `DrmPolicy.Parse("DRM")` maps to `None`; generated
  `DrmScheme.Unknown` from unrecognized Kodi `license_type` doesn't trigger
  refusal in verified source order. Actual verified **external-player ordering
  discrepancy**: `PlayerView.StartPlaybackCoreAsync` checks
  `ShouldUseExternalPlayer` before calling `MpvPlayer.OpenAsync`, and
  `ShouldUseExternalPlayer` doesn't check `DrmScheme`, so source inspection
  doesn't prove DRM refusal happens first for external player. No change was
  made. `DrmPolicy.UnsupportedErrorCode` applies when `DrmPolicy.Parse` returns
  non-`None`, not unconditionally for every raw scheme string, and only to
  in-app `MpvPlayer`, not external dispatch.
- No auto matching verified; `EpgAutoMatcher`, `EpgMatcher` upstream only in
  this Wiki unless Windows call found. `ChannelMap` requires explicit mapping.
- Standalone XMLTV only reads `title`, `desc`, `start`, `stop`, `channel`;
  no `CatchupUrl`, `<channel>`, `<icon>`, `<category>`, `<episode-num>`,
  `<sub-title>`, `<language>`, `<rating>`, DTD. `title` required; invalid
  programme skipped. No claim provider XMLTV has schedule / archive fields
  Windows drops only after verified reading.
- No recurring provider EPG / playlist scheduler verified; startup-only +
  manual + source-specific `Sync`. No claim periodic `DispatcherTimer`.
- `PlayerView.LoadEpgAsync` doesn't call `EpgPriority`; uses `StreamAsync`.
- `KidsChannelQuery.ListEpgKeysAsync` doesn't itself filter kids; verified
  `ListGuideChannelsAsync` does; don't infer all EPG key consumers filter.
- `SourceConnectionTester.Xtream` not generic tested. `GuideView.OnRefresh`
  shown requires matching Stalker; per-source settings used for Xtream /
  Stalker EPG.
- `GiveUpMs` no verified runtime. `CatchupCorrectionMin`. `CatchupDays`
  availability vs `CatchupResolver` output difference. `CatchupPreferHls`
  M3U not passed to `CatchupUrl.ForM3u` verified; Xtream used. `CatchupSource`
  + `CatchupType` provider-dependent.
- `Stalker` `Catchup*`, `Xtream` `Catchup` fields aren't shown populated by
  shown importers; provider XMLTV matching + auto matching **Unknown**.
- `Programme.SourceId`, `EpgFeed.SourceId`, `ChannelKey`, `EpgChannelId`
  matching depends explicit provider keys; no claim name-based matching.
- External player can't be said to receive headers / proxy / DRM / progress;
  shown only URL argument.
- `Source`-specific Referer / UserAgent / `PreferHls`, `CatchupPreferHls`,
  `CatchupDays`, `ServerTimeZone`, `GiveUpMs`, `CatchupCorrectionMin`,
  `CatchupSource`, `CatchupType`, `DrmScheme`, `Sync*`, `Epg*` details apply
  only verified paths. No placeholder claims.
- `Recording`, `VodDownload`, `Sports`, `Trending`, `TheIntroDB`, `LiveBuffer`,
  `PiP`, `Multiview`, `SoundOnly`, `PiP`, `Recording` separate / partial;
  not silently folded into this page's verified core.

## Source references

- **Repository:** `ruievmonteiro/OwnTV.Windows`; **version:** `0.3.3`;
  **commit:** `218de57d3ce244249932bf09d3dd0048e02dea30`; **verification:** Verified
  for named source / tests; Partially verified for real runtime / full parity.
- `src/OwnTV.Application/Ports/IPlaybackService.cs`; `IPlaybackUrlResolver.cs`;
  `StreamInfo.cs`; `src/OwnTV.Core/Playback/{DrmPolicy,LiveBufferPolicy,LiveReconnectPolicy,PlaybackSpeed,SubtitleStyle}.cs`.
- `src/OwnTV.Player.Mpv/{MpvPlayer,MpvPlaybackError,MpvStartLadder,MpvStreamInfo,PlaybackStateObservable}.cs`;
  `Native/{MpvHandle,MpvLibrary,MpvNative}.cs`; native `mpv`.
- `src/OwnTV.Desktop.App/Views/{MpvHost,PlayerView,GuideView,MainWindow,LiveView,MoviesView,MovieDetailView}.*`;
  `src/OwnTV.Desktop.App/{AppServices,StalkerPlaybackUrlResolver,VodPlaybackUrlResolver}.cs`.
- `src/OwnTV.Core/Domain/{Domain,Vod}.cs`; `src/OwnTV.Core/Ports/{Epg,Queries,Repositories}.cs`;
  `src/OwnTV.Core/F2/{EpgFeeds,CatchupResolver,Xtream}.cs`.
- `src/OwnTV.Infrastructure.Catalog/XmltvEpgSource.cs`; `M3uPlaylistParser.cs`;
  `XtreamClient.cs`; `XtreamCatalogImporter.cs`.
- `src/OwnTV.Infrastructure.Stalker/{StalkerEpgSource,StalkerEpgParser,StalkerUris,StalkerPortalClient}.cs`.
- `src/OwnTV.Infrastructure.Storage/{SqliteEpgStore,SqliteProgrammeQuery,SqliteEpgFeedStore,SqliteEpgSettings,SqliteSourceRepository,SqliteChannelQuery,SqliteVodQuery}.cs`;
  `Migrations.cs`.
- `src/OwnTV.Application/Recording/RecordingEngine.cs`; `src/OwnTV.Application/Playback/TheIntroDbClient.cs`.
- Relevant tests listed above. **Upstream Core:** `ahXN00/OwnTV_Core`, `core-1.0.72`, commit `2f5ff5368fd9218511a7632f44a3a97847aca359`, `player-core`, `CatchupUrl`, `CatchupResolver`, `ArchiveGuidePlan`, `Epg*`, `StalkerEpg*`, `Player*`, `Mpv*`, tests.
- **Upstream Mobile:** `ahXN00/OwnTV_Mobile`, commit `04db02b8ae6b6a73d6d8b787033ea0b17f4d6c9a`, `PlayerScreen`, `PlayerSourcesSheet`, `GuideViewModel`, `SettingsEpgSourcesPage`, `EpgSourcesViewModel`, `README.md`, `CHANGELOG.md`.

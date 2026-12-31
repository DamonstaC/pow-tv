# POW TV development handoff

The recovered baseline is POW TV v1.0.2 (`b3585dd`, version code 3), based on OwnTV 5.2.1 with modified OwnTV_Core 1.0.69 and libmpv 2026.10.4. Start with [README.md](README.md) and [POW_RELEASE.md](OwnTV/POW_RELEASE.md). The local handoff branch is `handoff/windows-baseline-v1.0.2`.

## What shipped

- v1.0.0 added POW branding, the `tv.powbox.player` ID, POW's GitHub update feed, relative Stalker artwork and file-backed movie playback.
- v1.0.1 moved named Stalker VOD show categories into Series, loaded paged seasons and episodes, and resolved a fresh episode file on play and reconnect. The README records 1,256 core tests and an authorized portal check that returned a playable episode link.
- v1.0.2 handles native Stalker Series returning `js:false` or HTTP 404 when VOD still has accessible show categories. It verifies VOD with a second request, imports those shows, skips pruning the native series cache on that incomplete pass, and can display a partial-sync warning. The commit adds regression tests for this behavior and for authentication and rate-limit failures.

## Upstream fixes worth testing

- OwnTV 5.2.2 improves Stalker redirect authentication, relative posters, film-catalogue series and its episodes, and sync on portals that throttle parallel requests. It also fixes Xtream boolean-response parsing and improves live-channel recovery and TV focus. [Release notes](https://github.com/ahXN00/OwnTV/releases/tag/v5.2.2)
- OwnTV 5.2.3 adds Stalker movie and episode linking by file ID, passes the episode number, retries throttled playback requests, and improves live tuning, catch-up scrubbing, and remote navigation. The focused core changes include `31cd80f5`, `c5d761e5`, and `24fff114`. [App notes](https://github.com/ahXN00/OwnTV/releases/tag/v5.2.3) · [Core notes](https://github.com/ahXN00/OwnTV_Core/releases/tag/core-1.0.73)
- Core 1.0.73 explicitly handles a native `js:false` response by checking the film catalogue after auth retry. It expects item-level `is_series` flags and selects the fallback when native Series is absent. POW also routes by category name when native and VOD shows coexist and explicitly protects its cached native series on a degraded pass. Verify a portal with missing flags, a mixed catalogue, and an existing POW library before replacing that logic. The upstream release brings database v58 and newer native playback libraries, so a focused playback backport is the smaller change if file linking is the only remaining failure. [Tagged sync source](https://github.com/ahXN00/OwnTV_Core/blob/core-1.0.73/core/src/main/java/tv/own/owntv/core/sync/StalkerSyncer.kt)

## Windows baseline

Run from `OwnTV` in PowerShell with JDK 21 in `JAVA_HOME` and an SDK in `ANDROID_HOME`. Use `platforms;android-37.0`, `build-tools;36.0.0` (selected by Gradle), and `platform-tools` for ADB.

On the recovery PC, Microsoft OpenJDK 21.0.13.1, SDK API 37.0 revision 2, and ADB 37.0.3 were provisioned under `%LOCALAPPDATA%\Temp\pow-tv-windows-toolchain`. ADB started successfully and listed zero connected devices. Use the following session settings on that PC. On another machine, point them at its own installation.

```powershell
$powTools = Join-Path $env:LOCALAPPDATA 'Temp/pow-tv-windows-toolchain'
$env:JAVA_HOME = (Get-ChildItem $powTools -Directory -Filter 'jdk-21*' | Select-Object -First 1).FullName
$env:ANDROID_HOME = Join-Path $powTools 'sdk'
$env:GRADLE_USER_HOME = Join-Path $powTools 'gradle'
.\gradlew.bat '-Powntv.corePath=../OwnTV_Core' :app:assembleStandardDebug :app:testStandardDebugUnitTest :OwnTV_Core:core:testDebugUnitTest :OwnTV_Core:player-core:testDebugUnitTest
```

The app and core are adjacent in this repository. Gradle 9.7.1 used the local patched core through its composite build. Standard debug assembled successfully. The APK is `OwnTV/app/build/outputs/apk/standard/debug/app-standard-debug.apk`. Android Build Tools verified `tv.powbox.player`, version 1.0.2 (3), both ARM ABIs, and the Android Debug signature.

The first run passed all 145 app and 420 player-core unit tests. Core passed 1,260 of 1,261 tests, including all 15 POW VOD Series tests. The failing `TimeshiftManagerTest` case `a player back long after the park gets fresh pieces, not the ones from before` timed out at the initial `saving` assertion (line 125) while the build was running. The standalone rerun with `:OwnTV_Core:core:testDebugUnitTest --max-workers=2` passed all 1,261 Core tests. Python was unavailable, so the optional hardcoded-text check was skipped.

## TV acceptance

1. **Stalker sync.** Enable Live TV, Movies and Series and run a normal sync. Use the affected portal whose native endpoint rejects Series and, if available, a portal with native Series. Check that VOD shows appear once under Series, regular films stay under Movies, and cached native entries survive a degraded sync. Keep the source and its cache while diagnosing an empty Series view.
2. **Stalker playback and artwork.** Tune several live channels and channel-surf. Open several file-backed movies and two episodes from different seasons. Check the actual episode plays, pause, seek forward and back, reopen, and retry playback. Check channel logos and movie, show and episode artwork after a relaunch.
3. **Xtream regression.** Add a separate test source and sync. Check live tuning, guide and channel changes, movie and series posters, movie and episode playback, and VOD pause, seek and resume. Where supported, try live catch-up and its scrub bar.
4. **Remote and update.** Navigate the rail, categories, posters, seasons and player controls using only D-pad, OK, Back and channel keys. Check focus after returning from playback, switching sources and waking the TV. Use a spare device for debug builds. Separately, install a higher-version APK signed with the existing POW release key over the release edition and verify sources, favorites and history survive. Record TV model, Android version, player engine, provider type and results with credentials and signed URLs redacted.

Keep the application ID and existing release-signing setup for updates. Store the release keystore, signing passwords and provider credentials outside Git. Ask before pushing or publishing.

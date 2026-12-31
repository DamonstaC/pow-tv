# POW TV

POW TV is a modified OwnTV 5.2.1 distribution, maintained separately by DamonstaC.
Modifications dated 2026-10-22: POW branding, separate application ID, POW update feed,
relative Stalker artwork URLs and file-backed Stalker movie playback.
Version 1.0.1 adds VOD-series category routing, paged seasons/episodes and fresh episode-file resolution.

The upstream GPLv3 licenses and copyright notices remain in both source repositories.
Distribute the complete matching app and core source, including build scripts and
dependency source/license information, alongside each binary release.

## Build

Use JDK 21 and the Android SDK requested by Gradle. Keep OwnTV_Core beside this folder.
Run `./gradlew -Powntv.corePath=../OwnTV_Core :app:assembleStandardRelease`.
Configure the signing variables documented in app/build.gradle.kts outside source control.
Keep and back up the POW signing key: every update must use the same key and application ID.

## Updates

The app checks GitHub Releases at `DamonstaC/pow-tv`.
Publish a stable tag such as `v1.0.1`, with increasing VERSION_CODE and VERSION_NAME,
a signed `POW-TV.apk`, release notes, and corresponding source archives.
Android asks the customer to approve installation; this is not silent remote installation.

The stable Downloader URL will be:
https://github.com/DamonstaC/pow-tv/releases/latest/download/POW-TV.apk

This URL becomes usable only after the repository and release are published.
A numeric Downloader code must then be registered for that URL.

## Initial TV acceptance test

Install beside OwnTV. Add a test Stalker account and refresh the catalogue.
Check posters, several file-backed movies, series, live channels and seeking.
Test Xtream separately. Then install a higher-version APK with the same key and confirm
saved sources and favourites survive. Do not embed subscription credentials in releases.

## Upstream sources

- OwnTV v5.2.1: https://github.com/ahXN00/OwnTV/tree/v5.2.1
- OwnTV_Core 1.0.69: the matching modified core is included alongside the app.
- OwnTV_libmpv v2026.10.4: https://github.com/ahXN00/OwnTV_libmpv/tree/v2026.10.4
  (commit f2b51ad0fa53ed21321b6a4bda7d236ecff37ef1). Its source and build scripts are included.

This initial build is for TV acceptance testing. A successful build and unit tests
are not proof of video playback, remote-control usability or upgrade installation on a TV.

## Updating from 1.0.0 to 1.0.1

Install the update over POW TV, then re-sync the Stalker source with Movies and
Series enabled. The new catalogue separates categories named TV Shows, Series,
K-Dramas and Natok, following the existing IPTVnator compatibility logic.
VOD-based shows use separate provider IDs, so they do not collide with native series.
If a catalogue-shrink warning leaves old movie entries, use Force clean sync after
confirming the new Series catalogue loaded successfully. This removes obsolete
catalogue entries; favourites on those formerly misclassified movie entries do not
transfer automatically to their new Series entries.

The category rule is based on provider category names. Unlabelled or mixed-content
categories may still need a provider-specific rule. Native Stalker series, live TV,
M3U and Xtream retain their existing playback paths.

## Version 1.0.2

Fixes a reproduced portal response: VOD categories succeed while native Series
returns js:false. The importer rechecks VOD authorization and imports its show
categories instead of aborting. Native authentication failures without working
VOD shows, rate limits and other network errors still propagate. A partial native
view cannot delete cached series. A source-sync warning may report the unavailable
native catalogue even while VOD-based shows import successfully.

Update over the installed app and run a normal source sync first. Do not remove
the source or force a clean sync while Series is still empty.

## Version 1.0.3

This backports Stalker compatibility fixes from [OwnTV 5.2.3](https://github.com/ahXN00/OwnTV/releases/tag/v5.2.3)
and [Core 1.0.73](https://github.com/ahXN00/OwnTV_Core/releases/tag/core-1.0.73).
Authentication uses the final portal address after a redirect. Playback links a
movie or episode by its file ID when the portal identifies a valid file, and sends
the episode number for VOD series. Throttled playback requests retry with a bounded
delay, and catalogue retries honor a longer portal delay. A failed movie open
returns to browsing with a playback notice.

The build uses version code 4 and keeps application ID `tv.powbox.player`, the
database schema, the existing catalogue IDs and saved Stalker playback locators.
Use the original POW TV release keystore to sign an in-place update. The public
certificate SHA-256 digest from the published 1.0.2 APK is
`58814d4b82cc0cdef83f396557e0be29fe0be8d8793b96be3473599ffb6bd3ee`.
Check the new APK with `apksigner verify --print-certs` and compare the digest before
installing it over POW TV. The original key and its passwords belong outside Git.

On the TV, install over 1.0.2, confirm existing sources and favorites before
syncing, then run a normal Stalker sync and check two movies and two episodes.
Try playback during a sync and check that a failed movie open returns to browsing.

### Clean install with the replacement key

`POW-TV-v1.0.3-clean-install.apk` uses the replacement signing key. Its public
certificate SHA-256 digest is
`250b1dbf493e737273ac5d4c156886cc3be368c05ab465c1eb5b0de7892dbb10`.
Future in-place updates to this installation must use the replacement key.

Before uninstalling 1.0.2, export Profiles & Sources and Favorites using
Settings → Backup & Restore. Save the backup outside the app's storage and use a
backup password to include saved provider passwords. After installing 1.0.3,
choose Restore from a backup file and confirm the sources and favorites came back.

The replacement keystore and its Windows user-protected password file are stored
outside the repository under `%LOCALAPPDATA%\POW TV\signing`. A portable signing
backup needs both the keystore and the password stored securely.

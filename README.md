<p align="center">
  <img src="assets/banner.png" alt="YouTube Patched — YouTube / YouTube Music / Gboard / MovieBox - Morphe">
</p>

# YouTube, YouTube Music, Gboard & MovieBox Morphe (Root & NonRoot)

[![Latest release](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyudharn%2FYouTube-Patched%2Fmain%2Fbadges%2Frelease.json)](https://github.com/yudharn/YouTube-Patched/releases/latest)
[![Total downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyudharn%2FYouTube-Patched%2Fmain%2Fbadges%2Fdownloads.json)](https://github.com/yudharn/YouTube-Patched/releases)
[![GitHub stars](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyudharn%2FYouTube-Patched%2Fmain%2Fbadges%2Fstars.json)](https://github.com/yudharn/YouTube-Patched/stargazers)

Patched YouTube, YouTube Music, Gboard and MovieBox builds made with [Morphe](https://morphe.software). YouTube and YouTube Music come in two variants: **ROOT** for rooted phones, and **NONROOT** for phones without root (the YouTube apps then sign in through the bundled MicroG Re). Gboard also comes as ROOT and NONROOT, while MovieBox ships as a single signed APK that installs without root. YouTube and YouTube Music use the [Morphe patches](https://github.com/MorpheApp/morphe-patches), Gboard uses [Gboard Patches](https://github.com/jasonwu1994/Gboard-patches) by jasonwu1994, and MovieBox uses [hxreborn patches](https://github.com/hxreborn/morphe-patches) by hxreborn. There's no code in this repo, just the [Releases](https://github.com/yudharn/YouTube-Patched/releases).

## Screenshots

<table align="center">
  <tr>
    <td align="center" valign="middle" width="33%">
      <img src="assets/screenshots/02-youtube-music.jpg" width="200" alt="YouTube Music home screen, signed in with a Google account"><br>
      <b>YouTube Music</b>
    </td>
    <td align="center" valign="middle" width="33%">
      <img src="assets/screenshots/01-youtube-premium.jpg" width="200" alt="YouTube Premium home screen, ads removed"><br>
      <b>YouTube</b>
    </td>
    <td align="center" valign="middle" width="33%">
      <img src="assets/screenshots/03-youtube-music-lyrics.jpg" width="200" alt="YouTube Music lyrics screen with translation"><br>
      <b>YouTube Music - Lyrics</b>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="33%">
      <img src="assets/screenshots/04-gboard-frosted-glass.jpg" width="200" alt="Gboard Frosted Glass settings"><br>
      <b>Gboard - Frosted Glass</b>
    </td>
    <td align="center" valign="middle" width="33%">
      <img src="assets/screenshots/06-gboard-custom-themes.jpg" width="200" alt="Gboard custom theme picker"><br>
      <b>Gboard - Costume Theme</b>
    </td>
    <td align="center" valign="middle" width="33%">
      <img src="assets/screenshots/05-gboard-patches.jpg" width="200" alt="Gboard patch settings menu"><br>
      <b>Gboard - Patches</b>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="33%">
      <img src="assets/screenshots/07-gboard-clipboard.jpg" width="200" alt="Gboard Clipboard settings"><br>
      <b>Gboard - Clipboard</b>
    </td>
    <td align="center" valign="middle" width="33%">
      <img src="assets/gboard-frosted-blur.gif" alt="Gboard Frosted Blur demo" width="200"><br>
      <b>Frosted Blur On Gboard</b>
    </td>
    <td align="center" valign="middle" width="33%">
      <img src="assets/screenshots/08-gboard-keys-layout.jpg" width="200" alt="Gboard Keys, Layout and Symbols settings"><br>
      <b>Gboard - Keys, Layout &amp; Symbols</b>
    </td>
  </tr>
</table>

The screenshots above show the ROOT builds for the YouTube/Gboard apps. How the builds differ from the default patch settings:

- **ROOT — no MicroG.** `MicroG support` (formerly `GmsCore support`) is off for the YouTube apps, so they keep the stock package name and sign in through regular Google Play Services.
- **NONROOT — MicroG for the YouTube apps.** `MicroG support` stays on, so the YouTube apps get a renamed package (`app.morphe.android.youtube` and `app.morphe.android.apps.youtube.music`) and sign in through a GmsCore/MicroG app. The matching [MicroG Re](https://github.com/MorpheApp/MicroG-RE/releases) APK is bundled in the release (`microg-<version>.apk`); install it separately. No root or CorePatch needed, and the apps install alongside the stock ones.
- **Gboard package name.** ROOT keeps the stock package (`Package Rename` off), so it replaces the stock Gboard. NONROOT renames it to `com.google.android.inputmethod.yudharn.latin`, so it installs alongside the stock Gboard instead.
- **MovieBox — single signed APK.** MovieBox is shipped as one APK (no ROOT/NONROOT split), package `com.community.oneroom`, signed with the build keystore. It installs without root or CorePatch.
- **Original Google signature (ROOT only).** The signing block from the stock APK is put back on the patched one, so Android and Play Services see the official app. Your account stays signed in across updates, no re-adding it every time. NONROOT builds are signed with the build keystore instead.
- **Original icon and name.** `Custom branding` is off for the YouTube apps in both variants, and Gboard's app name isn't changed in either. In the launcher the ROOT builds just look like the stock apps.
- **arm64-v8a only.** Other native libs are stripped from the YouTube apps to keep the APKs smaller. Gboard and MovieBox are built from arm64 APKs.

To tell these builds apart from official ones, look for these settings entries:

- YouTube and YouTube Music: **Morphe (Build By Yudharn)**
- Gboard: **Patches - Build By Yudharn**
- MovieBox: **hxreborn patches**

New builds come out on their own whenever there are new patches or a newer supported app version. A combined release holds YouTube, YouTube Music, Gboard (both variants) and MovieBox, plus the MicroG Re APK, and the apps that didn't change are carried over from the previous release. If a build fails, the release can still go out with the older APK of that app, so check the version in the file name. Gboard and MovieBox are also published as separate app-only releases.

## What's in the Gboard build

All patches that Gboard Patches enables by default, except `Package Rename` (the NONROOT build keeps `Package Rename` on, with the package renamed as described above). Both builds also remove the empty navigation-bar band under the keyboard, so the bottom key row extends to the screen edge. Some of the patches:

- Clipboard enhancements (retention time, item limit, preview lines) and Web Clipboard over LAN
- Custom themes, Frosted Glass (Android 12+ with cross-window blur) and a custom logo on the spacebar
- Incognito toggle, simple calculator, extra toolbar editing buttons
- Unlocked Gboard features such as AI writing tools, grammar check, OCR / Scan text and split keyboard
- Backup and restore for the patch settings and Gboard data
- Zhuyin input tweaks for Traditional Chinese

Some unlocked features may behave differently depending on your device, language or region. The full list is in the [Gboard Patches README](https://github.com/jasonwu1994/Gboard-patches#included-patches).

## What's in the MovieBox build

MovieBox is patched with [hxreborn patches](https://github.com/hxreborn/morphe-patches) (separate from the YouTube/Gboard Morphe patch lines). It ships as a single signed APK — no ROOT/NONROOT split and no MicroG needed.

- Package: `com.community.oneroom`, signed with the build keystore, installable without root or CorePatch.
- Settings entry: **hxreborn patches**.
- **Check for updates** in MovieBox settings (above the privacy row), and an update check on app start that offers the new APK when a newer build or patch bundle is released.
- MovieBox is also published as its own MovieBox-only release, and included in the combined release.

## Requirements

**ROOT builds (YouTube, YouTube Music, Gboard)**

- An arm64 phone with root (KernelSU, Magisk or APatch)
- Signature **and** digest verification disabled, e.g. with CorePatch (LSPosed) or a similar module

The digest check part matters. The APK carries Google's signature but the content is modified, so with digest verification still on, the install just fails.

**NONROOT builds (YouTube, YouTube Music, Gboard) and MovieBox**

- An arm64 phone — no root and no CorePatch needed
- For the NONROOT YouTube apps: the bundled MicroG Re APK from the same release, installed separately. The NONROOT YouTube apps sign in through it instead of Google Play Services
- MovieBox is a single signed APK with no MicroG dependency, so it just installs normally.

All builds are arm64-v8a only.

## Installing

1. Grab the APK you want from the [latest release](https://github.com/yudharn/YouTube-Patched/releases/latest) (ROOT or NONROOT for YouTube/YouTube Music/Gboard, or the MovieBox APK).
2. Optionally, check its hash against the SHA-256 list in the release notes.

**ROOT builds (YouTube, YouTube Music, Gboard)**

3. Install it over the stock app from the Play Store. Your existing data and account stay where they are.

Turn off auto-updates for YouTube, YouTube Music and Gboard in the Play Store, or it will replace the patched app with the stock one sooner or later.

**NONROOT builds (YouTube, YouTube Music, Gboard)**

3. For the YouTube apps, install the bundled `microg-<version>.apk` from the same release first, then the NONROOT YouTube or YouTube Music APK, and sign in through MicroG Re. The NONROOT apps use a different package name, so they install alongside the stock apps and your stock data/account are untouched.
4. NONROOT Gboard installs alongside the stock Gboard under its renamed package. Pick it in Settings → System → Keyboard (or the keyboard switcher) to use it.

**MovieBox**

3. Install the `MovieBox-<version>-Morphe-<patches>.apk` like a normal APK. No root, no CorePatch, and no MicroG needed.

**Before installing Gboard (ROOT):**

- Keep a second keyboard installed, so you can still type if something goes wrong.
- The version here is often older than the one in the Play Store, and Android blocks downgrades by default. Allow downgrades in CorePatch, or uninstall Gboard's updates first. Uninstalling updates clears Gboard's local data, and it won't help if the version that came with your ROM is also newer.

## Updating

Just install the newer APK of the same variant over the old one. Your patch settings carry over. For YouTube/YouTube Music/Gboard, ROOT and NONROOT are different apps (different package names), so switching variant means a fresh install — back up your settings first, uninstall the old variant, then install the other one. MovieBox is a single signed APK, so just install the newer MovieBox APK over the old one.

NONROOT builds and MovieBox are signed with the build keystore. If a future release is ever signed with a different key, Android will refuse the update with a signature mismatch: export your settings, uninstall the previous build, then install the new one.

MicroG Re is not updated by the in-app update check. When a release bundles a newer `microg-<version>.apk`, install it over the old one.

Before a big jump in versions, it's still worth backing up your settings. The YouTube apps have import/export in the Morphe settings, and Gboard has Backup & Restore in the patches settings.

## Update notice in the app

YouTube, YouTube Music and MovieBox check this repo when you open them (at most once every 30 minutes). When the latest release has a newer build of the app (a newer app version, or the same version built with newer patches), a dialog shows up. For YouTube/YouTube Music, the dialog offers the APK matching your variant: ROOT installs get the `-ROOT` APK, NONROOT installs get the `-NONROOT` one. MovieBox offers its single signed APK.

- **Download** downloads the APK with Android's download manager. Tap the notification when it's done to install it.
- **Skip this version** stops the dialog for that release only. A newer release shows it again.
- **Later** closes it. It comes back the next time you open the app, 30 minutes or more later.

The dialog also has a **Release notes** link that opens the release page on GitHub, with the changes and the SHA-256 of each APK.

To check by hand, open the app's settings and tap **Check for updates** (right below the Morphe entry on YouTube/YouTube Music, above the Patches entry on Gboard, or above the privacy row on MovieBox). A manual check ignores the 30-minute wait and a skipped release, and always tells you the result, even when you're already on the newest build. Gboard's manual check also offers the ROOT or NONROOT APK matching the installed package.

This replaces Morphe's own "patches update notice", so the setting for it in the Morphe settings has no effect. The bundled MicroG Re doesn't have an in-app update check, so check the [releases](https://github.com/yudharn/YouTube-Patched/releases) for its updates.

## Files in a release

| File | What it is |
|---|---|
| `YouTube-<version>-Morphe-<patches>-ROOT.apk` | YouTube, ROOT (stock package, no MicroG) |
| `YouTube-<version>-Morphe-<patches>-NONROOT.apk` | YouTube, NONROOT (renamed package, signs in through MicroG Re) |
| `YouTube-Music-<version>-Morphe-<patches>-ROOT.apk` | YouTube Music, ROOT (stock package, no MicroG) |
| `YouTube-Music-<version>-Morphe-<patches>-NONROOT.apk` | YouTube Music, NONROOT (renamed package, signs in through MicroG Re) |
| `Gboard-<version>-Morphe-<patches>-ROOT.apk` | Gboard, ROOT (replaces stock Gboard) |
| `Gboard-<version>-Morphe-<patches>-NONROOT.apk` | Gboard, NONROOT (renamed package, installs alongside stock) |
| `MovieBox-<version>-Morphe-<patches>.apk` | MovieBox (single signed APK, no root/CorePatch/MicroG needed) |
| `microg-<version>.apk` | MicroG Re for signing in on the NONROOT YouTube apps |

The release notes list the patch versions used and the SHA-256 hash of each APK. YouTube/YouTube Music, Gboard and MovieBox have separate patch version numbers. Pick `-ROOT` or `-NONROOT` for the YouTube/Gboard apps to match your phone — don't mix variants.

## Troubleshooting

**"App not installed" / install fails (ROOT builds)**
Digest or signature verification is still on. Check your CorePatch (or similar) settings, then reboot. (MovieBox is not a ROOT build — if it fails to install, the usual cause is a corrupt download or a signature mismatch with an older MovieBox build you installed before.)

**NONROOT update fails with a signature mismatch**
The release was signed with a different key than the installed build. Back up your Morphe settings, uninstall the previous NONROOT build, then install the new one.

**NONROOT YouTube apps won't let you sign in**
The NONROOT YouTube apps sign in through MicroG Re, not Google Play Services. Install the bundled `microg-<version>.apk` from the release and sign in there first, then open the YouTube app.

**Gboard fails to install with a version downgrade error (ROOT build)**
Your installed Gboard is newer than this build. See the notes under [Installing](#installing).

**"Add account" screen with an empty account list**
Your current install came from a build signed with a different key, for example a MicroG build or one patched on the phone. Back up your Morphe settings, uninstall, then install the build from here. After that, updates keep your account. Note this is about the ROOT build: the NONROOT YouTube apps have their own renamed package and sign in through MicroG Re, so ROOT and NONROOT installs never see each other's accounts.

**The app closes right after opening**
Grab a crash log and open an issue with it:

```bash
su -c "logcat -b crash -d" > /sdcard/crash.txt
```

**Why isn't this on the newest version from the Play Store?**
A build only uses the newest version its patches support. For Gboard that can be quite a bit behind the Play Store. Sometimes there's also a short delay before a proper arm64 APK of a new version is available to build from.

## Credits

- [Morphe patches](https://github.com/MorpheApp/morphe-patches) and [Morphe CLI](https://github.com/MorpheApp/morphe-desktop) by the Morphe team
- [MicroG Re](https://github.com/MorpheApp/MicroG-RE/releases), bundled in the releases for signing in on the NONROOT YouTube apps
- [Gboard Patches](https://github.com/jasonwu1994/Gboard-patches) by [jasonwu1994](https://github.com/jasonwu1994)
- [hxreborn patches](https://github.com/hxreborn/morphe-patches) by [hxreborn](https://github.com/hxreborn), used for the MovieBox builds
- Morphe itself builds on the earlier work of [ReVanced](https://github.com/ReVanced)

Please report bugs in the patches themselves to their own repo: [Morphe patches](https://github.com/MorpheApp/morphe-patches/issues) for the YouTube apps, [Gboard Patches](https://github.com/jasonwu1994/Gboard-patches/issues) for Gboard, [hxreborn patches](https://github.com/hxreborn/morphe-patches/issues) for MovieBox. Problems specific to these builds (install issues, crashes that don't happen when you patch with the same patches yourself) can go in this repo's issues.

## License

The patches inside these APKs are licensed under the GNU GPLv3, see [LICENSE](LICENSE). [NOTICE](NOTICE) carries the extra terms Morphe, Gboard Patches and hxreborn ask every derivative build to keep. The patch source code is at [MorpheApp/morphe-patches](https://github.com/MorpheApp/morphe-patches), [jasonwu1994/Gboard-patches](https://github.com/jasonwu1994/Gboard-patches) and [hxreborn/morphe-patches](https://github.com/hxreborn/morphe-patches). The bundled MicroG Re APK in NONROOT releases is licensed under the Apache License, Version 2.0, see [licenses/Apache-2.0.txt](licenses/Apache-2.0.txt); its source is at [MorpheApp/MicroG-RE](https://github.com/MorpheApp/MicroG-RE).

These builds are modified versions of the Morphe patches, not official Morphe builds. The changes (the update check, the "Check for updates" entry and the settings title) are not part of Morphe. Report problems with them here, not to the Morphe team.

YouTube, YouTube Music and Gboard are Google's apps and are not covered by that license. MovieBox is a third-party app and is not covered by that license either. This project has no connection to Google, the Morphe team, jasonwu1994 or hxreborn. The "Morphe" name and logo belong to the Morphe project. Use at your own risk.

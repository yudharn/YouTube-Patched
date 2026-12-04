# YouTube, YouTube Music & Gboard Morphe (Root, no MicroG)

[![Latest release](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyudharn%2FYouTube-Patched%2Fmain%2Fbadges%2Frelease.json)](https://github.com/yudharn/YouTube-Patched/releases/latest)
[![Total downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyudharn%2FYouTube-Patched%2Fmain%2Fbadges%2Fdownloads.json)](https://github.com/yudharn/YouTube-Patched/releases)
[![GitHub stars](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyudharn%2FYouTube-Patched%2Fmain%2Fbadges%2Fstars.json)](https://github.com/yudharn/YouTube-Patched/stargazers)

Patched YouTube, YouTube Music and Gboard builds made with [Morphe](https://morphe.software), for rooted phones. YouTube and YouTube Music use the [Morphe patches](https://github.com/MorpheApp/morphe-patches), Gboard uses [Gboard Patches](https://github.com/jasonwu1994/Gboard-patches) by jasonwu1994. There's no code in this repo, just the [Releases](https://github.com/yudharn/YouTube-Patched/releases).

## Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <a href="assets/screenshots/01-youtube-premium.jpg"><img src="assets/screenshots/01-youtube-premium.jpg" width="250" alt="YouTube Premium home screen, ads removed"></a><br>
      <sub><b>YouTube</b><br>Premium home, ads gone, stock icon and name</sub>
    </td>
    <td align="center" width="33%">
      <a href="assets/screenshots/02-youtube-music.jpg"><img src="assets/screenshots/02-youtube-music.jpg" width="250" alt="YouTube Music home screen, signed in with a Google account"></a><br>
      <sub><b>YouTube Music</b><br>Signed in through regular Play Services</sub>
    </td>
    <td align="center" width="33%">
      <a href="assets/screenshots/03-youtube-music-lyrics.jpg"><img src="assets/screenshots/03-youtube-music-lyrics.jpg" width="250" alt="YouTube Music lyrics screen with translation"></a><br>
      <sub><b>YouTube Music</b><br>Lyrics with translation</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="assets/screenshots/04-gboard-frosted-glass.jpg"><img src="assets/screenshots/04-gboard-frosted-glass.jpg" width="250" alt="Gboard Frosted Glass settings"></a><br>
      <sub><b>Gboard - Frosted Glass</b></sub>
    </td>
    <td align="center" width="33%">
      <a href="assets/screenshots/06-gboard-custom-themes.jpg"><img src="assets/screenshots/06-gboard-custom-themes.jpg" width="250" alt="Gboard custom theme picker"></a><br>
      <sub><b>Gboard - Costume Theme</b></sub>
    </td>
    <td align="center" width="33%">
      <a href="assets/screenshots/05-gboard-patches.jpg"><img src="assets/screenshots/05-gboard-patches.jpg" width="250" alt="Gboard patch settings menu"></a><br>
      <sub><b>Gboard - Patches</b></sub>
    </td>
  </tr>
</table>

How these builds differ from the default patch settings:

- **No MicroG.** `GmsCore support` is off for the YouTube apps, so they keep the stock package name and sign in through regular Google Play Services.
- **Same package name for Gboard.** `Package Rename` is off, so it installs over the stock Gboard instead of next to it.
- **Original Google signature.** The signing block from the stock APK is put back on the patched one, so Android and Play Services see the official app. Your account stays signed in across updates, no re-adding it every time.
- **Original icon and name.** `Custom branding` is off for the YouTube apps, and Gboard isn't renamed. In the launcher they just look like the stock apps.
- **arm64-v8a only.** Other native libs are stripped from the YouTube apps to keep the APKs smaller. Gboard is built from the arm64-v8a APK.

To tell these builds apart from official ones, look for these settings entries:

- YouTube and YouTube Music: **Morphe (Build By Yudharn)**
- Gboard: **Patches - Build By Yudharn**

New builds come out on their own whenever there are new patches or a newer supported app version. A release holds all three apps, and the ones that didn't change are carried over from the previous release. If a build fails, the release can still go out with the older APK of that app, so check the version in the file name.

## What's in the Gboard build

All patches that Gboard Patches enables by default, except `Package Rename`. Some of them:

- Clipboard enhancements (retention time, item limit, preview lines) and Web Clipboard over LAN
- Custom themes, Frosted Glass (Android 12+ with cross-window blur) and a custom logo on the spacebar
- Incognito toggle, simple calculator, extra toolbar editing buttons
- Unlocked Gboard features such as AI writing tools, grammar check, OCR / Scan text and split keyboard
- Backup and restore for the patch settings and Gboard data
- Zhuyin input tweaks for Traditional Chinese

Some unlocked features may behave differently depending on your device, language or region. The full list is in the [Gboard Patches README](https://github.com/jasonwu1994/Gboard-patches#included-patches).

## Requirements

- An arm64 phone with root (KernelSU, Magisk or APatch)
- Signature **and** digest verification disabled, e.g. with CorePatch (LSPosed) or a similar module

The digest check part matters. The APK carries Google's signature but the content is modified, so with digest verification still on, the install just fails.

No root? Then these builds aren't for you. Use Morphe Manager with MicroG instead.

## Installing

1. Grab the APK you want from the [latest release](https://github.com/yudharn/YouTube-Patched/releases/latest).
2. Optionally, check its hash against the SHA-256 list in the release notes.
3. Install it over the stock app from the Play Store. Your existing data and account stay where they are.

Turn off auto-updates for YouTube, YouTube Music and Gboard in the Play Store, or it will replace the patched app with the stock one sooner or later.

**Before installing Gboard:**

- Keep a second keyboard installed, so you can still type if something goes wrong.
- The version here is often older than the one in the Play Store, and Android blocks downgrades by default. Allow downgrades in CorePatch, or uninstall Gboard's updates first. Uninstalling updates clears Gboard's local data, and it won't help if the version that came with your ROM is also newer.

## Updating

Just install the newer APK over the old one. Your patch settings carry over.

Before a big jump in versions, it's still worth backing up your settings. The YouTube apps have import/export in the Morphe settings, and Gboard has Backup & Restore in the patches settings.

## Update notice in the app

YouTube and YouTube Music check this repo when you open them (at most once every 30 minutes). When the latest release has a newer build of the app (a newer app version, or the same version built with newer patches), a dialog shows up:

- **Download** downloads the APK with Android's download manager. Tap the notification when it's done to install it.
- **Skip this version** stops the dialog for that release only. A newer release shows it again.
- **Later** closes it. It comes back the next time you open the app, 30 minutes or more later.

The dialog also has a **Release notes** link that opens the release page on GitHub, with the changes and the SHA-256 of each APK.

To check by hand, open the app's settings and tap **Check for updates**, right below the Morphe entry. A manual check ignores the 30-minute wait and a skipped release, and always tells you the result, even when you're already on the newest build.

This replaces Morphe's own "patches update notice", so the setting for it in the Morphe settings has no effect. Gboard doesn't have the dialog, so check the [releases](https://github.com/yudharn/YouTube-Patched/releases) for Gboard updates.

## Files in a release

| File | What it is |
|---|---|
| `YouTube-<version>-Morphe-<patches>-ROOT.apk` | YouTube |
| `YouTube-Music-<version>-Morphe-<patches>-ROOT.apk` | YouTube Music |
| `Gboard-<version>-Morphe-<patches>-ROOT.apk` | Gboard |

The release notes list the patch versions used and the SHA-256 hash of each APK. The YouTube apps and Gboard have separate patch version numbers.

## Troubleshooting

**"App not installed" / install fails**
Digest or signature verification is still on. Check your CorePatch (or similar) settings, then reboot.

**Gboard fails to install with a version downgrade error**
Your installed Gboard is newer than this build. See the notes under [Installing](#installing).

**"Add account" screen with an empty account list**
Your current install came from a build signed with a different key, for example a MicroG build or one patched on the phone. Back up your Morphe settings, uninstall, then install the build from here. After that, updates keep your account.

**The app closes right after opening**
Grab a crash log and open an issue with it:

```bash
su -c "logcat -b crash -d" > /sdcard/crash.txt
```

**Why isn't this on the newest version from the Play Store?**
A build only uses the newest version its patches support. For Gboard that can be quite a bit behind the Play Store. Sometimes there's also a short delay before a proper arm64 APK of a new version is available to build from.

## Credits

- [Morphe patches](https://github.com/MorpheApp/morphe-patches) and [Morphe CLI](https://github.com/MorpheApp/morphe-desktop) by the Morphe team
- [Gboard Patches](https://github.com/jasonwu1994/Gboard-patches) by [jasonwu1994](https://github.com/jasonwu1994)
- Morphe itself builds on the earlier work of [ReVanced](https://github.com/ReVanced)

Please report bugs in the patches themselves to their own repo: [Morphe patches](https://github.com/MorpheApp/morphe-patches/issues) for the YouTube apps, [Gboard Patches](https://github.com/jasonwu1994/Gboard-patches/issues) for Gboard. Problems specific to these builds (install issues, crashes that don't happen when you patch with the same patches yourself) can go in this repo's issues.

## License

The patches inside these APKs are licensed under the GNU GPLv3, see [LICENSE](LICENSE). [NOTICE](NOTICE) carries the extra terms Morphe asks every derivative build to keep. The patch source code is at [MorpheApp/morphe-patches](https://github.com/MorpheApp/morphe-patches) and [jasonwu1994/Gboard-patches](https://github.com/jasonwu1994/Gboard-patches), which has its own [NOTICE](https://github.com/jasonwu1994/Gboard-patches/blob/main/NOTICE).

These builds are modified versions of the Morphe patches, not official Morphe builds. The changes (the update check, the "Check for updates" entry and the settings title) are not part of Morphe. Their source code, and the scripts that apply them while building, are in the workflow at [yudharn/Builder]. Report problems with them here, not to the Morphe team.

YouTube, YouTube Music and Gboard are Google's apps and are not covered by that license. This project has no connection to Google, the Morphe team or jasonwu1994. The "Morphe" name and logo belong to the Morphe project. Use at your own risk.

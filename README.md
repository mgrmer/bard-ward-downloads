<div align="center">

<img src="assets/icon.svg" width="128" height="128" alt="Bard Ward logo">

# Bard Ward

**The soundtrack for your game night.**<br>
One person plays music, ambience and sound effects from their computer.<br>
Everyone else at the table hears it live, while you keep talking in your usual voice call.

[![Latest version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmgrmer%2Fbard-ward-downloads%2Fmain%2Flatest.json&query=%24.version&label=latest%20version&color=e8b64c)](https://github.com/mgrmer/bard-ward-downloads/releases)
![macOS 14.2 or later](https://img.shields.io/badge/macOS-14.2%2B%20·%20Apple%20silicon-555?logo=apple&logoColor=white)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%2F%2011-555?logo=windows&logoColor=white)

### [⬇️ Download for Mac](https://github.com/mgrmer/bard-ward-downloads/releases/download/v0.4.0/BardWard-0.4.0-6825f0b.dmg) &nbsp;·&nbsp; [⬇️ Download for Windows](https://github.com/mgrmer/bard-ward-downloads/releases/download/v0.4.0/BardWard-0.4.0-6825f0b-x64-setup.exe)

<sub>Version 0.4.0 · <a href="https://github.com/mgrmer/bard-ward-downloads/releases">All versions</a> · <a href="https://www.darkwave.se/bard-ward/">Product page</a></sub>

</div>

---

## What is Bard Ward?

Bard Ward is a small app for tabletop role-playing groups that play online. The game master (or anyone in the group) picks a music app or a set of sound files and presses **Go live**. The other players simply press **Listen** and hear the same soundtrack, in stereo, at the same moment.

It does **not** replace your voice chat. Keep using Discord, Zoom or whatever you already use to talk. Bard Ward just takes care of the music, so nobody has to share their screen or fight with the call's audio settings.

|  | 🎙️ Broadcast | 🎧 Listen | 🔁 Take turns |
|---|---|---|---|
| **What happens** | The host picks one source (an app such as Music or Spotify, or local sound files) and goes live. Only that source is sent, never your microphone or other sounds. | Everyone else hears the live soundtrack, each with their own volume and mute. | Any member of the campaign can host next time. Nobody needs a new invite. |

A room holds up to **10 people**: one host and nine listeners.

## What you need

- ✅ **An [Umbra](https://umbra.darkwave.se) account.** You sign in to Bard Ward with it, using Google, Discord, Patreon or Twitch.
- ✅ **A campaign in Umbra.** Each Umbra campaign is its own Bard Ward room. Everyone who should listen must be a member of that campaign.
- ✅ **A supported computer:**

| Computer | Works on | Download |
|---|---|---|
| 🍎 **Mac** | macOS 14.2 (Sonoma) or later, on a Mac with Apple silicon (M1 or newer) | [BardWard-0.4.0-6825f0b.dmg](https://github.com/mgrmer/bard-ward-downloads/releases/download/v0.4.0/BardWard-0.4.0-6825f0b.dmg) |
| 🪟 **Windows** | Windows 10 version 2004 or later, or Windows 11 (64-bit) | [BardWard-0.4.0-6825f0b-x64-setup.exe](https://github.com/mgrmer/bard-ward-downloads/releases/download/v0.4.0/BardWard-0.4.0-6825f0b-x64-setup.exe) |

> [!NOTE]
> Bard Ward is still in development. Apps for iPhone, iPad, Android and older Macs exist but are not available for download yet.

## Install it

<details open>
<summary><b>🍎 On a Mac</b></summary>
<br>

1. Download the **.dmg** file above.
2. Open it, then drag **Bard Ward** onto the **Applications** folder.
3. Open Bard Ward from your Applications folder or Launchpad.

The Mac app is signed and checked by Apple, so it opens without any warnings. The first time you broadcast, macOS asks whether Bard Ward may record audio from other apps. Allow it, or Bard Ward cannot hear the app you want to play.

</details>

<details open>
<summary><b>🪟 On Windows</b></summary>
<br>

1. Download the **setup.exe** file above.
2. Double-click it and follow the installer.
3. Start Bard Ward from the Start menu.

> [!IMPORTANT]
> Windows may show a blue box saying **"Windows protected your PC"**. This appears because the installer is not yet signed with a paid certificate, not because something is wrong with it. Click **More info**, then **Run anyway**.

</details>

## Your first game night

1. **Sign in.** Open Bard Ward and choose how you sign in to Umbra. Your browser opens. Sign in there, then come back to the app.
2. **Pick your campaign.** Click **Campaigns** in the top-left corner and choose the campaign you are playing tonight.
3. **Listening?** Press **Listen**. That's it. Use the slider to set your own volume.
4. **Hosting?** Switch to **Broadcast**, choose a source and press **Go live**.
   - **Application:** pick a running app, such as your music player or a soundboard.
   - **Sound files:** play music and effects stored on your computer.
5. **Done for the night?** Press **Stop broadcasting**. Next session, anyone in the campaign can be the host.

> [!TIP]
> Use headphones. Then your microphone won't pick up the music and send it into your voice call a second time.

<details>
<summary><b>Hosting from Windows 10?</b></summary>
<br>

Windows 11 lets Bard Ward pick up a single app directly. Windows 10 cannot do that, so on Windows 10 you broadcast with **Computer sound**. It needs the free [VB-CABLE](https://vb-audio.com/Cable/) virtual audio cable, and Bard Ward shows you how to set it up. Everything played through the cable is broadcast, including notification sounds. Set your call app's speaker to your headset so the call stays out of the broadcast.

Listening, and broadcasting **Sound files**, work on Windows 10 without VB-CABLE.

</details>

## Questions

<details>
<summary><b>How do I update to a new version?</b></summary>
<br>

Download the new version from this page and install it the same way, over the old one. On a Mac, replace the app in your Applications folder when asked.

</details>

<details>
<summary><b>It says I can't open the campaign's room. What now?</b></summary>
<br>

Make sure you are a member of that campaign in Umbra. Ask the campaign's game master to add you if you're not.

</details>

<details>
<summary><b>Can I check that my download is genuine?</b></summary>
<br>

Yes. Every file has a SHA-256 checksum listed in [`latest.json`](latest.json) and on the [release page](https://github.com/mgrmer/bard-ward-downloads/releases). To compare:

- **Mac** (Terminal): `shasum -a 256 ~/Downloads/BardWard-*.dmg`
- **Windows** (PowerShell): `Get-FileHash $HOME\Downloads\BardWard-*-setup.exe`

The long code it prints should match the one listed.

</details>

## About this page

This repository only holds the finished installers for Bard Ward. It contains no source code.

<details>
<summary><b>For developers: <code>latest.json</code></b></summary>
<br>

[`latest.json`](latest.json) describes the newest stable version for each platform. The [Bard Ward product page](https://www.darkwave.se/bard-ward/) reads it to show the current version and download links. It is updated automatically after each release has been checked.

```json
{
  "schemaVersion": 2,
  "version": "0.4.0",
  "tag": "v0.4.0",
  "assets": {
    "macos":   { "version": "0.4.0", "name": "…dmg", "url": "…", "size": 3435476, "sha256": "…" },
    "windows": { "version": "0.4.0", "name": "…exe", "url": "…", "size": 47093132, "sha256": "…" }
  }
}
```

Each platform can point to a different version: a Windows-only release keeps the last Mac download, and the other way around. Downloads are only published once their checksums have been verified.

</details>

---

<div align="center">
<sub>Made by <a href="https://www.darkwave.se">Darkwave</a> · Questions? Write to <a href="mailto:info@darkwave.se">info@darkwave.se</a></sub>
</div>

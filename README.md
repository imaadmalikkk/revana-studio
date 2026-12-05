# Revana Studio

A free video editor for Mac and Windows. Edit on a real timeline, and let your AI (Claude) do the editing with you. Add a [Revana](https://revana.si) key to make AI clips right inside the timeline. The editor works without a key.

## Download

Get the latest version from **[Releases](../../releases/latest)**:

| Computer | File |
| --- | --- |
| Windows 10 or 11 (64-bit) | `Revana-Studio-x64-Setup.exe` |
| Mac with Apple silicon (M1 or newer) | `Revana-Studio-mac-arm64.dmg` |

### Windows

1. Run `Revana-Studio-x64-Setup.exe`. It installs and opens by itself.
2. If Windows says **"Windows protected your PC"**, click **More info**, then **Run anyway**. This shows because the app isn't signed yet.

Revana Studio then appears in the Start menu under **Revana**. iPhone videos (HEVC) need Microsoft's free *HEVC Video Extension*. Without it, the app tells you it can't play those clips.

### Mac

1. Open `Revana-Studio-mac-arm64.dmg` and drag **Revana Studio** into **Applications**.
2. Open it from Applications. The first time, the Mac asks if you're sure you want to open an app downloaded from the internet. Click **Open**.

The Mac app is signed and checked by Apple (notarized). The same app also comes as `Revana-Studio-mac-arm64.zip` if you'd rather unzip it.

## Tested

Before each release, a robot installs the app on Mac and Windows and uses it the way a person would. It drags files in, edits, plays, makes captions from speech and exports an MP4, and the whole run is filmed. Version 0.216.3 passed all 30 checks on Windows and 32 on Mac, plus 1,648 automated tests. The Mac run also made an AI picture and an AI video with a Revana key, and the signed Mac app passed all 30 checks again.

## Not yet

- The Windows app isn't signed yet, which is why Windows shows the warning above.
- There are no automatic updates. Download a new version from Releases when one comes out.

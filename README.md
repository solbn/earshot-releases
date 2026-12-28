# Earshot

A real-time analyser, calibrated SPL meter and scrolling spectrogram for
Windows 11, made for FOH and booth use. Earshot works with a USB measurement
mic (for example a miniDSP UMIK-1), or with one channel of an audio interface.
It runs fully offline.

This repository holds the **release downloads only**.

**[Download the latest release](https://github.com/solbn/earshot-releases/releases/latest)**

Earshot was called "RTA SPL" before version 2.2.0.

## What's in each release

| File | What it is |
| --- | --- |
| `Earshot_<version>_x64-setup.exe` | The installer. **Most people want this one.** It installs for your user only, with no admin rights needed. |
| `Earshot_<version>_x64-portable.exe` | A single exe that runs without installing, handy on a USB stick. |
| `Earshot_<version>_x64-setup.exe.sig` | The installer's update signature, used by **Install update from file** (see below). |
| `SHA256SUMS.txt` | Checksums for checking that a download is intact. |
| `latest.json` | Read by the app's **Check for updates** button. You don't need to download it. |

## Requirements

- Windows 11, 64-bit. Earshot uses the Microsoft Edge WebView2 runtime that
  comes with Windows 11, so the installer downloads nothing.
- A measurement mic or an audio interface.
- Microphone access for desktop apps must be turned on in Windows:
  Settings > Privacy & security > Microphone.

## Installing

1. Download `Earshot_<version>_x64-setup.exe` from the
   [latest release](https://github.com/solbn/earshot-releases/releases/latest)
   and run it.
2. The installer isn't code-signed, so Windows SmartScreen may say "Windows
   protected your PC". Click **More info**, check that the file name is as
   above, then click **Run anyway**.
3. Start **Earshot** from the Start menu.

**Moving from RTA SPL (2.1.0 or older):** Windows treats Earshot as a
separate app, so it installs alongside RTA SPL. Your settings, presets and
mic calibration files carry over automatically. Once Earshot opens with your
settings:

1. Uninstall "RTA SPL" in Settings > Apps.
2. Leave "Delete the application data" unticked.

If "Start with Windows" was on, Earshot takes it over.

## Updating

**Online:** in Earshot, go to **Settings > About > Check for updates**.

- Earshot only goes online when you press that button.
- If there's a newer version, it shows what changed.
- **Install and restart** downloads the update, checks its signature and
  installs it over the top. Then Earshot opens again with your settings,
  presets and calibration files kept.
- Don't do this mid-show.

**Offline (for PCs that are never online):**

1. On any PC, download the new `Earshot_<version>_x64-setup.exe` **and** its
   `.sig` file from the
   [releases page](https://github.com/solbn/earshot-releases/releases).
2. Copy both into the same folder, for example on a USB stick.
3. In Earshot, go to **Settings > About > Install update from file…** and
   pick the installer.

Earshot refuses an installer that has no `.sig`, one whose signature doesn't
match, and one that is older than (or the same as) the version already
running.

## Checking a download

Every installer is signed with ICC's update key (key ID `6E83345B366BAF1E`).
Earshot checks that signature before installing any update, whichever way
the update arrives.

To check by hand that a download isn't damaged, compare its hash with
`SHA256SUMS.txt` in PowerShell:

```powershell
Get-FileHash .\Earshot_<version>_x64-setup.exe -Algorithm SHA256
```

## Privacy and network use

- No telemetry or accounts. Earshot opens no ports and runs no background
  services.
- The only time it goes online is when someone presses **Check for
  updates**. It then makes HTTPS requests to `github.com` and GitHub's
  download servers (`objects.githubusercontent.com` and
  `release-assets.githubusercontent.com`). If those are blocked, use
  **Install update from file**.
- Settings, presets, calibration files and the audit log are stored in
  `%APPDATA%\ICC\rta-spl`. That folder name dates from before the rename and
  is kept so nothing is lost.

## Uninstalling

Use Settings > Apps > Earshot > Uninstall. Your settings folder
(`%APPDATA%\ICC\rta-spl`) is left in place. Delete it by hand if you want a
clean slate.

## Measurement note

Earshot's frequency weightings follow the IEC 61672 tolerances. Earshot
itself is not a certified Class 1 or Class 2 sound level meter. SPL readings
are labelled:

- **Estimated (Mic Cal)** when they come from the mic's calibration file.
- **Calibrated (Acoustic Ref)** after a check with an acoustic calibrator.

---

© ICC

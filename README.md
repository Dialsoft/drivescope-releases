# DriveScope

Drive tester for Windows by Dialsoft LLC (theITguy.com). Tests SSDs, hard drives and USB flash drives – health (S.M.A.R.T.), speed benchmarks, fake-capacity check, secure erase, partition tools, which operating system is on the drive – and prints test labels on a Brother QL label printer for resale.

## Download

Current version: **1.22.1** · Windows 10 or 11, 64-bit. Both downloads are the same program; pick one:

| | |
|---|---|
| **[⬇ Installer – DriveScope-Setup.exe](https://github.com/Dialsoft/drivescope-releases/raw/main/DriveScope-Setup.exe)** (recommended) | Installs just for you (no administrator password needed to install), adds Start menu and Desktop shortcuts and an uninstaller. Settings go in `%AppData%\DriveScope`, test reports in `Documents\DriveScope Reports`. |
| **[⬇ Portable – DriveScope.exe](https://github.com/Dialsoft/drivescope-releases/raw/main/DriveScope.exe)** | No installation: save it in a folder you can write to (Desktop, `C:\Tools` or a USB stick – not Program Files) and double-click it. Settings and reports stay next to the file. |

- If Windows shows **“Windows protected your PC”**, click **More info → Run anyway**.
- DriveScope asks for administrator rights each time it starts, because it reads drives directly.
- It opens in your web browser and keeps running in the system tray (bottom-right of the taskbar).
- Checksums (SHA-256): [DriveScope.exe.sha256](DriveScope.exe.sha256) · [DriveScope-Setup.exe.sha256](DriveScope-Setup.exe.sha256)

## Manual & video

- **[User manual](USER-MANUAL.md)** – also on the web at [dialsoft.com/drivescope/manual](https://dialsoft.com/drivescope/manual/) and as a [printable PDF](https://dialsoft.com/drivescope/DriveScope-Manual.pdf).
- **[Explainer video (2½ min)](drivescope-explainer.mp4)** – also on [dialsoft.com/drivescope](https://dialsoft.com/drivescope/#video).
- Inside DriveScope, every button and setting has a tooltip, and the **📖 Manual** button opens the manual.

## Updates

DriveScope checks this page a few seconds after it starts and every 6 hours, and offers new versions with one click (or installs them automatically when idle, if you switch that on). Installed and portable copies both update themselves. Each update is verified against its published SHA-256 checksum before it installs, and never during a test or erase.

## What's new

See [CHANGELOG.md](CHANGELOG.md) for every version. Latest (1.22.0):

- **Tabs by type of drive** (mSATA · SATA HD · M.2 · 2.5" SSD · USB · All) – each shows only the tools that apply to that kind of drive; the tab of a drive you plug in opens by itself.

- **Hard drives read the way each maker means them** (Seagate, WD, HGST, Toshiba, Samsung, Fujitsu, Maxtor), **CMR/SMR** detection, **conveyance self-test**, and a recommended test order for hard drives and SSDs.

- **⏏ Safely remove** for USB drives (mSATA/M.2 adapters, docks, sticks), and mSATA drives recognized automatically.
- **⏻ Power button:** shut down or restart the PC from the DriveScope page – for drives in an internal M.2/SATA slot – now, or when the running test finishes.
- **Seagate FARM check:** catches used Seagate drives whose S.M.A.R.T. hours were reset to sell them as new.
- **Response-time analysis:** every read of a scan is timed; weak spots the drive has to retry are flagged even when nothing fails.
- **Full surface scan options:** passes, scan a range, resume a cancelled scan.
- **Temperature & health history** graphs (24 hours / 7 days / all).
- **Benchmark options** like CrystalDiskMark: profiles, runs, random or zero data, 70/30 mix.
- **Erase patterns:** zeros, random, or random then zeros.

---
© Dialsoft LLC. Built with Claude. QR codes by QR Code Generator for JavaScript © Kazuhiko Arase (MIT license).

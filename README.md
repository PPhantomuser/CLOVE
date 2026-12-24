<div align="center">

<img src="assets/icon.png" width="96" height="96" alt="Clove App Icon" />

# Clove

**The offline-first smart board classroom hub — zero internet, zero phone apps, zero extra hardware.**

*One app on the classroom board. Every teacher, every lecture, every day — fast, private, and offline.*

![Offline-First](https://img.shields.io/badge/Mode-100%25_Offline_First-success)
![Zero Phone App](https://img.shields.io/badge/Phone_App-None_Required-informational)
![Platforms](https://img.shields.io/badge/Platforms-Windows_OPS_%7C_macOS_%7C_Android-blue)
![License](https://img.shields.io/badge/License-All_Rights_Reserved-red)

</div>

---

**Clove** transforms a cluttered, Wi-Fi-dependent classroom interactive panel into a clean, private, instant-resume teaching console. Installed **only on the smart board**, teachers sign in with a 4-digit PIN, pick their subject, and resume yesterday's exact PDF page and ink annotations in seconds.

> **Note on Source Code:** This public repository hosts product information, releases, documentation, and issue tracking only. Source code is currently kept private (**All Rights Reserved**).

---

## Why Clove?

Every college lecture, faculty silently lose **5 to 10 minutes** before teaching even begins:
- Vendor screen-share apps break when campus Wi-Fi blocks cloud relays or internet drops.
- Built-in smart board menus bury files and whiteboards under clutter, ads, and pop-ups.
- Pen-drive explorers are tiny, slow, and forget where yesterday's lecture stopped.
- Shared boards mean constant re-uploading, re-finding page 14, and re-logging out of personal accounts.

**Clove fixes all of this in one lightweight app.**

---

## Screenshots

| Teacher Profile Picker | 4-Digit PIN Pad (Shuffle & Recovery) |
| :---: | :---: |
| ![Clove Home Screen](screenshots/01-home.png) | ![Clove PIN Pad](screenshots/02-pin-pad.png) |

| Subject Workspace & Smart Resume | Hybrid QR & 6-Digit Laptop Join Code |
| :---: | :---: |
| ![Clove Workspace](screenshots/03-workspace.png) | ![Clove QR and Laptop Code](screenshots/04-qr-and-laptop-code.png) |

<p align="center">
  <strong>Zero-App Phone Remote (Upload, Clicker, Mirror Live, Send Link)</strong><br /><br />
  <img src="screenshots/05-phone-remote.png" alt="Clove Phone Remote" width="280" />
</p>

---

## Key Features

- **100% Offline-First:** Teacher profiles, PINs, PDFs, videos, images, QR multi-file uploads, wireless slide clicker, live screen/camera mirroring, annotations, USB playback, and Guest Mode all work with **zero internet** over local Wi-Fi or a hotspot.
- **Zero Phone App:** Scan one QR code with any phone camera to upload single files, batches, or entire folders, flip slides, send links, or mirror live — works across **Chrome and Safari** (with automatic Compatibility Mode fallback).
- **6-Digit Laptop Join Code:** On a laptop, open the short address shown on the board and enter the 6-digit code to share your screen or files — no QR scan or long URL typing.
- **Optional Anywhere Mode:** Supports cross-network (4G/5G/Any Wi-Fi) connections via a zero-storage relay when configured, with automatic offline LAN fallback.
- **Netflix-Style Teacher Profiles & Smart Resume:** Personal 4-digit PIN profiles (with Argon2id hashing, lockout protection, Shuffle Keypad, and one-time 6-digit recovery code) remember each subject's exact PDF page and annotations.
- **Private Locker (AES-256-GCM):** Confidential files are encrypted at rest on disk, hidden from phone remotes, and permanently wiped on mid-semester subject handover while preserving Course Material.
- **Touch Annotations & Zoom-to-Area:** Draw with Pen, Highlight, and Eraser over PDFs, auto-save ink per page, zoom `50%–400%` or drag a **Zoom Area** box around any diagram, and export **Save Snapshot** PNGs.
- **Auto-Wiping Incognito Micro-Browser:** Open Google Classroom, Drive folders, or coding tools in an incognito window that wipes all cookies and logins on close or lock.
- **Smart USB Pen Drive Launcher:** Detects inserted pen drives automatically, filters OS junk files, and supports direct playback or copying into subjects with `.board_bookmark.json` resume.
- **Guest Mode & Admin Console:** Temporary isolated Guest Mode (wiped on exit), Admin mid-semester subject handover, storage ceiling + SHA-256 deduplication + LRU cleanup, and optional bell schedule.

---

## How It Works in 10 Seconds

1. Open **Clove** on the classroom smart board.
2. Tap your name, enter your 4-digit PIN, and choose a subject.
3. Tap **Add from Phone (QR)** to scan from a phone — or use the **6-digit code** on a laptop.
4. Present slides, zoom, draw annotations, mirror live, or open USB files seamlessly.
5. Tap **Lock / Switch Teacher** at the end of class to revoke remote links, wipe the incognito browser, and save your place.

---

## Downloads & Installation

Pre-built installers will be published on the **[Releases](../../releases)** page:
- **Windows OPS:** `Clove-setup.exe`
- **Android Smart Board Panel:** `Clove.apk`
- **macOS (Preview / Demo):** `.dmg` / `.app`

*(No accounts, no cloud subscriptions, no extra hardware required.)*

---

## Privacy & Security

- **Local-First Storage:** All teacher files, profiles, and annotations stay on the smart board's local SQLite database and disk.
- **No Telemetry or Tracking:** Clove does not upload classroom files to any cloud server or require third-party accounts.
- See [SECURITY.md](SECURITY.md) for details on encryption, session security, and reporting vulnerabilities.

---

## Feedback & Bug Reports

Found a bug or have a feature idea for your classroom? Please open an issue on the **[Issues](../../issues)** tab.

---

## License

Copyright (c) 2026 Rajat Bhure (PPhantomuser). **All Rights Reserved.**

See [LICENSE](LICENSE) for full terms. Future versions of Clove may be released under an open-source license at the copyright holder's discretion.

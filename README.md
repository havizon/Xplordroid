<p align="center">
  <img src="./assets/xplodroid-banner.svg" alt="XploDroid Banner" width="100%" />
</p>

# XploDroid

**Fast Native Android File Manager · 16 KB C11 Core · Material 3**

[![Google Play](https://img.shields.io/badge/Google%20Play-XploDroid-01875F?logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.havizon.xplodroid)
[![Version](https://img.shields.io/badge/Release-v1.1.6-0EA5E9)](#download--installation)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026--36)-3DDC84)](#system-requirements)
[![Page Alignment](https://img.shields.io/badge/ELF%20Alignment-16%20KB%20Ready-00BFA5)](#system-requirements)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-D32F2F)](./LICENSE)
[![Developer](https://img.shields.io/badge/Developer-HAVIZON%20(DK47)-1976D2)](https://havizon.com)

> **Language:** **English** | [Tiếng Việt](./README_VI.md)

---

## Overview

**XploDroid** (`com.havizon.xplodroid`, current release **`v1.1.6`**) is a lightweight, native Android file manager built with Kotlin, Jetpack Compose Material 3, and a 16 KB page-aligned C11 native core. Engineered for responsive everyday speed, low memory footprint, and crash-safe transfers, **XploDroid** runs smoothly across modern Android devices with zero ads and zero bloat.

> **Official Distribution & Closed-Source Notice:**
> To protect binary integrity and end-user security, **XploDroid** is distributed officially via **[Google Play Store](https://play.google.com/store/apps/details?id=com.havizon.xplodroid)** and **[havizon.com](https://havizon.com/products)**. Raw APK binaries are not hosted on GitHub. This public repository serves as the official project overview, release notes, documentation, and issue tracker. Source code is proprietary (**[All Rights Reserved](./LICENSE)**).

---

## Interface & Capabilities (`v1.1.6`)

<p align="center">
  <img src="./assets/xplodroid-showcase.svg" alt="XploDroid v1.1.6 Capabilities Preview" width="100%" />
</p>

---

## Key Features (`v1.1.6`)

### Storage Explorer & Crash-Safe Transfers
- **Local & External Storage:** Browse internal shared storage (`/storage/emulated/0`), SD cards, and USB OTG drives seamlessly via Android Storage Access Framework (SAF).
- **Smooth File Operations:** Multi-select (`long-press` selection), Copy, Cut, Inline Paste across folders, Rename, Create File/Folder, Sort, Instant Search, Bookmarks, Recent files, and quick Library filters (`Images`, `Videos`, `Audio`, `Documents`, `Archives`, `APK`).
- **WAL Transfer & Recycle Bin:** Resumable journaled copy/move (`.xpart`) with crash recovery, built-in Recycle Bin restore/permanent shred, SWR directory snapshot caching, and two-tier L1/L2 thumbnails.

### 16 KB C11 Native Core & Security
- **Fast Native Integrity Core:** `16 KB` page-aligned C11 shared library (`libxplocore.so`) computing `XXH64` and `BLAKE3` hashes alongside `SHA-256`, `MD5`, and `CRC32` verification.
- **Threat & Spoof Protection:** Magic-byte extension spoofing verification, isolated sandbox parsing (`isolatedProcess` AIDL service), strict **Zip-Slip** path traversal guards, and hardened R8 `fullMode` release protection.
- **Privacy Controls:** `android:allowBackup="false"` and one-tap **Nuclear Wipe** to erase app databases, caches, and preferences immediately.

### Archives, Built-in Viewers & Wi-Fi P2P
- **Multi-Format Archive VFS:** Browse inside and extract `.zip`, `.7z`, `.tar`, `.tar.gz` (`.tgz`), `.tar.xz`, and `.tar.bz2` archives directly.
- **Built-in Viewers & Tools:** Pinch-to-zoom Image viewer, Video player, seekable Audio player, Windowed `O(1)` memory Text/Code/CSV/Markdown viewer, native Android `PdfRenderer` PDF viewer, and installed App Manager.
- **LocalSend v2 (Wi-Fi P2P):** Encrypted TLS local network discovery and direct device-to-device file transfers with SHA-256 TOFU fingerprint verification and explicit user approval.
- **Localization & Themes:** Full **English** & **Tiếng Việt** interface, with Light, Dark, AMOLED Black, and Dynamic Color Material 3 themes.

---

## Download & Installation

<p align="left">
  <a href="https://play.google.com/store/apps/details?id=com.havizon.xplodroid">
    <strong>Install XploDroid v1.1.6 on Google Play Store →</strong>
  </a>
</p>

| Channel | Version | Package ID | Notes |
| :--- | :--- | :--- | :--- |
| **[Google Play Store](https://play.google.com/store/apps/details?id=com.havizon.xplodroid)** | `v1.1.6` | `com.havizon.xplodroid` | Official channel; Play Protect verified, automatic updates, omits `REQUEST_INSTALL_PACKAGES`. |
| **[HAVIZON Products](https://havizon.com/products)** | `v1.1.6` | `com.havizon.xplodroid` | Official developer portal and product announcements. |

> **Security Advisory:** Always install **XploDroid** directly from **Google Play** or **[havizon.com](https://havizon.com/products)**. Never install modified APK files from third-party sites.

---

## System Requirements

| Requirement | Specification |
| :--- | :--- |
| **OS Version** | Android `8.0` (`API 26`) through Android `16` (`compileSdk 36`, `targetSdk 35`) |
| **Supported ABIs** | `arm64-v8a`, `armeabi-v7a`, `x86_64` |
| **Memory Page Size** | `16 KB` ELF page-size aligned (`zipalign -c -P 16`: PASS) |
| **Package ID** | `com.havizon.xplodroid` |

---

## Documentation & Support

- **[Tiếng Việt README](./README_VI.md)** — Tài liệu tổng quan bằng tiếng Việt
- **[GitHub Releases](https://github.com/havizon/Xplordroid/releases)** — Official release notes and version announcements
- **[Bug Reports & Feedback](https://github.com/havizon/Xplordroid/issues)** — Report issues or suggest improvements
- **[License](./LICENSE)** — Proprietary License (All Rights Reserved)
- **Official Website:** [`https://havizon.com`](https://havizon.com) · [`https://havizon.com/products`](https://havizon.com/products)

---

## License & Copyright

Copyright © 2026 **HAVIZON (DEV: DK47)**. **All Rights Reserved.**

Unauthorized copying, modification, reverse engineering, or redistribution of XploDroid source code, assets, or compiled binaries is strictly prohibited without prior written permission. See **[LICENSE](./LICENSE)** for full terms.

# SciReader — Official Releases

**Minimalist Dark Academic Workspace for Literature Review, PDF Annotation, Academic Phrasebook, and Research Notes.**

> This repository hosts official pre-built installers for **SciReader** (macOS, Windows, and Linux).

## Download

Go to the [**Releases**](../../releases) page to download the latest installer for your operating system:

| Platform | File | Notes |
| --- | --- | --- |
| **macOS (Apple Silicon M1/M2/M3/M4)** | `SciReader_1.2.3_arm64.dmg` | Native `arm64` build |
| **Windows (64-bit)** | `SciReader_1.2.3_win64.zip` | Windows 10 / 11 (Extract & run `SciReader.exe`) |
| **Linux (x86_64)** | *Coming soon* | Ubuntu / Debian |

---

## Installation Instructions

### macOS (Apple Silicon)
1. Download `SciReader_1.2.3_arm64.dmg` from **Releases** and open it.
2. Drag **`SciReader.app`** into **`Applications`**.
3. Because this build is not Apple-notarized, macOS Gatekeeper may block the first launch. Run this command once in **Terminal**:
   ```bash
   xattr -cr /Applications/SciReader.app
   ```
4. Open **SciReader** from Launchpad or `/Applications`.

> **User Data Location:** All your papers, notes, phrasebook entries, and `library.db` are stored locally in `~/Library/Application Support/SciReader/`.

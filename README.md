<p align="center">
  <img src="assets/btg_mediaorganizer_logo.png" alt="BTG Media Organizer Logo" width="220" />
</p>

# BTG Media Organizer

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-0078D6?style=flat-square&logo=windows)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.0.0-2EA043?style=flat-square)
![Licensing](https://img.shields.io/badge/Licensing-BTG%20Ed25519%20Offline%20Lease-F59E0B?style=flat-square)

**BTG Media Organizer** is a Windows desktop utility built by **Bearded Technical Group** for bulk-organizing TV show and movie libraries, synchronizing companion subtitles, cleaning stale Emby/Jellyfin `.nfo` and artwork metadata, and scrubbing `.nfo` trees into a normalized, queryable SQLite database.

---

## Screenshot Gallery

### 1. Media Renamer & NFO Cleaner — TV Shows Preview
![TV Shows Renamer Preview](screenshots/01-renamer-tv-preview.png)

### 2. Media Renamer & NFO Cleaner — Movies Preview
![Movies Renamer Preview](screenshots/02-renamer-movies-preview.png)

### 3. Excluded Folders Manager
![Excluded Folders Dialog](screenshots/03-excluded-folders-dialog.png)

### 4. NFO Scrubber → SQLite Database
![NFO Scrubber SQLite View](screenshots/04-nfo-scrubber-sqlite.png)

---

## Key Features

- **Smart TV & Movie Parsing (`guessit`)**: Automatically extracts canonical show/movie titles, release years, season/episode numbers (including multi-episode ranges like `S04E02-E03`), and episode titles while stripping noisy release tags and leading index prefixes (`01.`, `25.`).
- **Online Metadata Verification**: Resolves official titles and release years via **TMDB v3 API** with automatic **TVMaze** fallback for TV shows (no API key required for TVMaze).
- **Safe Dry-Run Preview & Granular Control**: Inspect every proposed rename, matched subtitle, and stale metadata file before touching disk. Toggle individual rows (`☑`/`☐` or `Space`), edit target filenames inline, or permanently exclude folders from future scans.
- **Companion Subtitle Renaming**: Automatically detects and renames matching `.srt`, `.sub`, `.ass`, `.ssa`, `.vtt`, and `.idx` files while preserving language/forced suffixes (e.g., `.en.srt`).
- **Emby / Jellyfin "Navigate NFO" Cleanup**: Optionally queues stale `.nfo`, `-thumb.jpg`, `poster.jpg`, `fanart.jpg`, and `folder.jpg` files for clean deletion so your media server regenerates fresh metadata.
- **NFO Scrubber → Normalized SQLite DB**: Recursively parses Kodi/Emby/Jellyfin XML `.nfo` files (`movie`, `tvshow`, `episodedetails`) into indexed `media_items`, `unique_ids`, and `media_genres` SQLite tables with full artwork and media-file cross-references.

See [FEATURES.md](FEATURES.md) for the complete categorized feature breakdown.

---

## Installation

1. Download **`BTG-MediaOrganizer-Setup.exe`** from the Bearded Technical Group downloads portal (`https://beardedtechnicalgroup.ca/downloads/MediaOrganizer/`).
2. Run the installer (per-user install into `%LOCALAPPDATA%\Programs\BTG_MediaOrganizer` — no administrator elevation required).
3. Launch **BTG Media Organizer** from the Start Menu or Desktop shortcut and activate with your BTG license key.

---

## BTG Licensing & Auto-Updates

### Offline-Capable Ed25519 Licensing
- Product ID: `btg-mediaorganizer`
- On first launch, enter your BTG license key to bind this PC's deterministic Windows HWID with `license.beardedtechnicalgroup.ca`.
- Signed 14-day offline leases are stored in `%APPDATA%\BeardedTechnicalGroup\btg-mediaorganizer\license.dat` and verified locally with an embedded Ed25519 public key.
- A silent background refresh runs every **6 hours** while online to extend your lease and enforce server revocations (`HTTP 403`).
- Use **License → License Info & Deactivate...** at any time to inspect your lease or release your seat for transfer to another PC.

### Automatic Background Updates
- Feed URL: `https://beardedtechnicalgroup.ca/downloads/MediaOrganizer/latest.yml`
- Packaged builds automatically check for updates **8 seconds** after startup and every **4 hours** thereafter (or on demand via **Updates → Check for Updates**).
- New installers are downloaded in the background to `%LOCALAPPDATA%\BTG_MediaOrganizer\updates`, verified via **SHA-512**, and can be applied via one-click **Install & Restart** or silently on application exit.

---

## Tech Stack

- **Language & GUI**: Python 3.12, Tkinter / `ttk`
- **Media Parsing & Metadata**: `guessit`, `babelfish`, `rebulk`, `requests`, TMDB API v3, TVMaze API
- **Database**: SQLite 3 (`sqlite3` standard library)
- **Security & Integrity**: `cryptography` (Ed25519 signature verification), SHA-512 update verification
- **Packaging**: PyInstaller 6 (`--onedir`) + Inno Setup 6 (`BTG-MediaOrganizer-Setup.exe`)

---

## Building from Source

```powershell
# 1. Install dependencies
pip install -r requirements.txt
pip install pyinstaller pillow

# 2. Run unit tests
python -m unittest discover -s tests -v

# 3. Build single-file Windows installer + IIS update manifest
.\build-installer.ps1
```

Build outputs in `dist/`:
- `dist\BTG-MediaOrganizer-Setup.exe` — Single-file Windows installer
- `dist\latest.yml` — Auto-updater manifest with SHA-512 checksum
- `dist\web.config` — IIS MIME types & `Cache-Control: no-cache` headers

---

*Built and maintained by **Bearded Technical Group** — [beardedtechnicalgroup.ca](https://beardedtechnicalgroup.ca)*

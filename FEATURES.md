# BTG Media Organizer — Feature List

Comprehensive breakdown of all capabilities included in **BTG Media Organizer v1.0.0**.

---

## 1. Media Renamer & NFO Cleaner (Tab 1)

### Intelligent Media Parsing
- Powered by `guessit` for accurate extraction of show titles, movie titles, release years, season numbers, episode numbers, and episode titles.
- Supports both **TV Shows** and **Movies** workflows from a unified interface.
- Multi-episode file support (formats ranges such as `S04E02-E03`).
- Automatic folder-hierarchy fallback to infer show or movie titles when filenames are incomplete or numeric.
- Leading index prefix stripping for numbered movie releases (e.g., `01.Inception.2010...` → `Inception (2010)`).
- Supports all major video containers: `.mkv`, `.mp4`, `.avi`, `.mpg`, `.mpeg`, `.m4v`, `.wmv`, `.ts`, `.mov`, `.flv`, `.webm`.

### Online Metadata Verification
- Optional **TMDB v3 API** lookup for canonical TV show and movie titles and release years.
- Automatic **TVMaze** fallback for TV shows (works out of the box with no API key).
- Built-in per-session metadata caching to avoid redundant API requests across large libraries.

### Customizable Naming & Safe Filesystem Handling
- Configurable naming templates for both TV (`{title} S{season}E{episode}`) and Movies (`{title} ({year})`).
- Supported template tokens: `{title}`, `{year}`, `{season}`, `{episode}`, `{episode_title}`.
- Automatic Windows filename sanitization (replaces `:` with ` -`, strips illegal characters `<>:"/\|?*`, normalizes whitespace and trailing dots).
- Case-only safe two-step rename handling on Windows NTFS/FAT volumes and collision protection (never overwrites existing target files).

### Companion Subtitles & Emby/Jellyfin NFO Cleanup
- Automatically pairs and renames companion subtitle files (`.srt`, `.sub`, `.ass`, `.ssa`, `.vtt`, `.idx`) while preserving language/hearing-impaired suffixes.
- **Navigate NFO** mode detects and queues stale `.nfo` and artwork files (`.jpg`, `.jpeg`, `.png`, `.webp`, plus `movie.nfo`, `poster.jpg`, `fanart.jpg`, `folder.jpg`) for removal so Emby/Jellyfin regenerates clean metadata.

### Interactive Dry-Run Preview & Exclusions
- Full scan-and-preview Treeview before any file is renamed or deleted.
- Per-item include/exclude checkboxes (`☑`/`☐` click or `Space` key), multi-select batch include/exclude, and Check All / Uncheck All controls.
- Inline right-click **Edit New Filename...** override for manual fine-tuning of individual items.
- Persistent **Excluded Folders** manager (add, remove, clear, or exclude directly from preview rows) that skips excluded directories and their subfolders on all future scans.
- Automatic skipping of Windows system directories (`$RECYCLE.BIN`, `System Volume Information`, `$WINDOWS.~BT`, `Recovery`).
- Real-time dark-themed operation log and progress status counter.

---

## 2. NFO Scrubber → SQLite Database (Tab 2)

- Recursively scans media trees for Kodi/Emby/Jellyfin `.nfo` XML files (`<movie>`, `<tvshow>`, `<episodedetails>`, and custom root tags).
- Extracts rich structured metadata: `title`, `originaltitle`, `sorttitle`, `showtitle`, `season`, `episode`, `year`, `premiered`, `aired`, `rating` (including nested `<ratings><rating><value>`), `mpaa`, `runtime`, `studio`, `tagline`, `plot`, `genres`, and external IDs (`imdb_id`, `tvdb_id`, `tmdb_id`, plus full `uniqueid` attribute mapping).
- Automatically cross-references local media files, thumbnails, posters, and fanart paths alongside relative folder structure.
- Persists to a normalized SQLite 3 database with `ON CONFLICT(nfo_file_path) DO UPDATE` idempotent upserts across three tables:
  - `media_items` (indexed by `media_type`, `imdb_id`, `tvdb_id`)
  - `unique_ids` (foreign-keyed with `ON DELETE CASCADE`)
  - `media_genres` (foreign-keyed with `ON DELETE CASCADE`)
- Live Treeview summary of all scrubbed records plus detailed XML/error logging.

---

## 3. Configuration & Desktop UX

- Persistent user settings stored in `~/.media_organizer_config.json` (last paths, media mode, naming templates, TMDB key, Navigate NFO toggle, and excluded folders).
- Non-blocking background worker threads keep the Tkinter UI responsive during large drive scans, batch renames, and SQLite scrubs.
- Clean menu bar (`File`, `License`, `Updates`, `Help`) and bottom status bar for instant visibility into license and update state.

---

## 4. BTG Licensing & Security

- **Ed25519 Offline-Capable Licensing** (`btg-mediaorganizer`) bound to a deterministic 64-character SHA-256 Windows Hardware ID (HWID).
- Obfuscated, sharded embedded Ed25519 public key with in-memory integrity verification before scan, rename, and scrub operations.
- Modal startup activation gate with one-click Machine HWID copy and live activation feedback.
- 6-hour silent background lease refresh with automatic UI lock and local `license.dat` removal upon `HTTP 403` revocation.
- Built-in **License Info & Deactivate** dialog for viewing lease expiration and releasing the PC's seat online.

---

## 5. Automatic Updates & Windows Installer

- Background auto-updater against `https://beardedtechnicalgroup.ca/downloads/MediaOrganizer/latest.yml` (8s startup check + 4h periodic checks in packaged builds, plus manual **Check for Updates**).
- Live download progress reporting with mandatory **SHA-512** (or SHA-256) integrity verification before staging.
- One-click **Install & Restart** as well as automatic silent installation when quitting the application.
- Single-file per-user Inno Setup 6 Windows installer (`BTG-MediaOrganizer-Setup.exe`) with Start Menu & optional Desktop shortcuts and IIS deployment tooling (`generate_update_manifest.py`, `iis-updates.web.config`, `deploy_update.ps1`).

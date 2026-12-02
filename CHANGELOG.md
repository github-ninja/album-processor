# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

- Restore detailed processing logs and show Deezer download status in Telegram.

### Fixed

- Use the matched Discogs track titles on import instead of the store's edition
  labels, so `(2021 Remastered Edition)` no longer reaches tags or file names.
- Recognise edition noise inside a mixed bracket, keeping a real version note:
  `Kingdom Of The Blind (Third I Mix - 2021 Remastered Edition)` → `(Third I Mix)`.
  Full library maintenance can now canonicalise such titles.
- Infer artist and album title from flat `Artist – Album` download folders when
  audio tags do not contain the artist.
- Ignore technical audio labels used as track titles and recover catalogue titles
  by position only when the complete tracklist and independent evidence agree.
- Resolve confirmed release artist variations in track artist tags and filenames.

### Changed

- Remove temporary maintenance backups after the published album is verified.
  Interrupted cleanup resumes from the maintenance record.

### Fixed

- Resolve a release's Discogs artist name variation to the credited artist
  entity for imports and full library maintenance.

## [1.2.0] — 2026-11-19

### Fixed

- Library maintenance preserves established album punctuation during local
  cleanup and requires a compatible ordered track programme before applying
  another edition's titles or credits. Timings and the master guard spelling changes,
  and repeated transcription differences preserve established spelling. Catalogue
  capitalization and punctuation variants leave existing title styling intact.
- Discogs release lookup follows the master link directly and uses master
  search as fallback. Maintenance reuses its confirmed result for titles,
  genres and credits. Video editions cannot win from one-sided track overlap.
- Track performing artists use the name credited on the matched Discogs edition.
- Maintenance stores the approved Deezer cover in the plan and applies it
  offline after verifying the image digest.

- Import records publication and archives before moving library albums, and can
  resume interrupted source cleanup. Approval checks the download and compared
  library versions under the worker lock.
- Maintenance stages edits per album, rejects stale snapshots and keeps the
  complete original in the archive. Same-title folders with different track
  programmes are no longer proposed as duplicates.
- Discogs searches past rejected results, counts repeated track matches once
  and keeps alternate recordings separate from their master. Artwork upgrades
  require matching artwork.
- Deezer checks a fresh file snapshot, retains quarantined copies and revisits
  recent release dates for late catalogue additions. Release words in ordinary
  titles no longer exclude an album from discovery.
- Converted and split audio is checked for incomplete decoding. Known lower
  source rates no longer trigger upconvert prompts from resampling. Passports
  count a flat top across analysis blocks and ignore malformed loudness tags.
- The bot terminates its worker process groups on shutdown. Public Compose
  enables an init process and gives the worker time to exit.

- `/fixlibrary` streams album-by-album progress and Discogs output to container logs,
  updates its Telegram status periodically and sends a heartbeat while planning.
- A matched release's master ID takes priority if the independent title search
  returns a conflicting master. Edition scoring includes track order, and
  `/fixlibrary all` will not change album identity from a partial tracklist or
  one whose matching titles conflict with the local order.
- `/fixlibrary all` now canonicalises track titles and filenames from a matched
  Discogs release by unique numeric positions or a complete sequential vinyl-side
  tracklist. Partial, ambiguous or mismatched tracklists are not used to rewrite titles.

## [1.1.1] — 2026-11-03

### Fixed
- Gate every Deezer import on a confirmed album identity and exact track count,
  including `/newalbum` discovery and explicit CLI paths. Quarantine incomplete
  folders, retain sources when verification is unavailable, and persist album IDs
  in import jobs so queue restarts do not lose established identities.
- An unavailable Deezer track count no longer means a download is complete.

## [1.1.0] — 2026-11-03

### Changed — import architecture
- Prepare imports in private library-side workspaces, retain original downloads until
  publication, restore replaced albums on publication failure and recover interrupted
  post-publication cleanup on the next import request.
- Persist import jobs, decisions and matched Discogs release/master IDs as atomic JSON
  records. Restore decision buttons after restart and reject changed downloads.
- Separate track planning from writes, share retained tag values between conversion
  and maintenance, and deliver structured import summaries with distinct lookup states.
- Version mastering measurements and reuse stored Discogs identification in opinions.
  No new dependencies or background import tasks.

### Added
- Mastering passport: DR (TT DR Meter method), hard-clipping flat tops, loudness and
  true peak for every album, with a 🟢/🟡/🔴 grade in the import report.
- `/quality` (CLI `--quality`): the most crushed albums, or one album track by track.
- The bot sets its `/` command menu on start, visible in the owner's chat only.

### Added — Anton
- The bot has a name: Anton. It sets it in Telegram itself.
- `/opinion <name>` and a button under every import report: Anton's verdict on an
  album's mastering and editions, written by a Gemini model (`GEMINI_API_KEY`,
  `GEMINI_MODEL`, `GEMINI_PROXY`) from a dossier of facts — passport, Discogs
  editions, credits and notes, the listener profile in `.album_processor/listener.md`.
  An overloaded model (HTTP 503) hands over to `GEMINI_FALLBACK_MODEL`; the prompt
  carries reading scales for DR, flat tops and true peak.

### Added — Deezer retries
- A partial Deezer download is queued again, up to three tries in all; deezer-downloader
  keeps the tracks it has and fetches the missing ones.  A whole album clears its earlier
  copy from `deezer/incomplete/`.

### Added — not found in Discogs
- The import report identifies albums without a confirmed Discogs match, preserving
  available source years and genres, so misspelt or transliterated artists are noticed.

### Added — Deezer
- `/deezer <query>`: search Deezer, download an album through deezer-downloader and
  file it; `/newreleases` gets a download button under every new album.
- deezer-downloader's albums folder is picked up by `/newalbum` (not while it is
  downloading); partly available albums are moved to `deezer/incomplete/`.

### Fixed
- Audit hardening: collision-safe batch renames with rollback; strict CUE indices
  and track numbers; source images retained on tagging failures; unknown audio
  subfolders and symlinks protected from destructive processing.
- Preserve MP3/M4A artwork during tag cleanup, write multi-value M4A fields and
  release/remixer metadata, propagate tag-write errors instead of reporting success.
- Serialize CLI state changes across processes; cancel and reap processor children
  and the release poller during bot shutdown. One failed album no longer aborts the queue.
- Validate stale library plans, destinations and tag values before applying; keep
  canonical album tags after hygiene fixes; recompute totals and coordinate ALAC conversion.
- Treat an unreachable downloader as busy, validate task paths and count real,
  distinct downloaded tracks. Preserve previous partial downloads on repeated failure.
- Retry transient Discogs failures, reject low-confidence album titles and unrelated
  artist metadata, and preserve source years when lookup fails.
- Refresh cached passport track names and loudness; measure only matching albums
  for named quality queries; reject corrupt JSON state instead of silently resetting it.
- Do not advance new-release cursors after partial API failure. Average spectral
  power by channel to avoid phase cancellation. Gemini falls back on empty responses;
  opinion prompts no longer claim audible damage from counters alone.
- Remove a release year after the artist prefix before searching Discogs
  ("Rammstein - 1997 - Sehnsucht" searches for "Sehnsucht").
- Discogs requests use X25519 key exchange to avoid handshake timeouts on network
  paths incompatible with hybrid post-quantum TLS, retaining TLS 1.3 and certificate checks.
- Suppress HTTP client INFO logs in the bot, including routine Telegram polling
  requests whose URLs contain the bot token; warnings and errors remain visible.
- Artist matching recognises Latin letters that Unicode decomposition leaves intact
  ("Trentemoller" / "Trentemøller"): artist prefixes are removed before Discogs
  searches, and matched albums and tracks take the original artist spelling.
- An "Artist - Album" folder is recognised when file names dropped the artist's punctuation:
  deezer-downloader's "BremerMcCoy - Ordet" for "Bremer/McCoy".
- Track artists come from Discogs when it names them: a store's "HollowGraphik + Code Rising"
  becomes "Code Rising; HollowGraphiK" ("+" is not split blindly: Florence + the Machine).
- Folder names like "2000 M3" (year and title without a dash) are understood.
- Titles match across compatibility forms, accents and bracketed subtitles:
  "M3" finds Discogs' "M³ (Daily Assortment Of Sound)".
- `/newreleases` (CLI `--releases`): new albums by the library's artists from Deezer —
  albums only, no reissues or remix/live albums; automatic checks only when scheduled
  (`daily` / `weekly` / `monthly`, `stop`), silent without news; possible namesakes
  reported separately with the reason.
- An album already in the library is no longer replaced silently: the bot compares
  both passports and asks (`REPLACE_ACTION`, `ask` in the bot, `replace` on the CLI).

### Changed
- Multi-disc albums: a copy of `Cover.jpg` in every disc folder; one placed there by hand is kept.
- `requirements.txt` pins the full dependency tree; direct dependencies moved to `requirements.in`.

## [1.0.0] — 2026-10-24

First public release.

### Import
- New albums from the downloads folder: nested or flat layouts, multi-disc albums.
- Whole-album images split by CUE sheet, sample-exact (UTF-8, UTF-16, cp1251 sheets).
- ALAC, APE, WAV and hi-res FLAC converted to FLAC 16/44.1 (soxr VHQ, TPDF dither).
- Spectral detection of lossy→lossless upconverts with a spectrogram and a decision in Telegram.

### Metadata
- Discogs master title, original year, genres, tracklist, credits and release type,
  with a tracklist check against the files.
- Artist spelling from Discogs, aliases, joint and featured credits, remixers kept in titles.
- Tags: `RELEASETYPE`, `COMPILATION`, `REMIXER` and ReplayGain 2.0 with true peaks.
- Covers from Deezer or the download, 1000×1000, embedded in every track.

### Library maintenance
- `/fixlibrary`: plan → review → apply for names, tags, covers, format, ReplayGain,
  release types and duplicates; journal and moved-aside copies for every change.

[Unreleased]: https://github.com/github-ninja/album-processor/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/github-ninja/album-processor/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/github-ninja/album-processor/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/github-ninja/album-processor/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/github-ninja/album-processor/releases/tag/v1.0.0

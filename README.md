# Album Processor

[![Tests](https://github.com/github-ninja/album-processor/actions/workflows/tests.yml/badge.svg)](https://github.com/github-ninja/album-processor/actions/workflows/tests.yml)
![Python 3.13](https://img.shields.io/badge/python-3.13-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

*[Русская версия](README.ru.md)*

A self-hosted Telegram bot that turns whatever lands in your downloads folder
into a clean, consistent FLAC library — named, tagged and covered after
[Discogs](https://www.discogs.com), loudness-tagged with ReplayGain, checked
for fake lossless — and keeps that library tidy afterwards.

You drop an album into `downloads/`, send `/newalbum` to the bot, and a minute
later it sits in `music/Artist/YYYY - Album/` the way you would have filed it
by hand. Built for [Navidrome](https://www.navidrome.org) and foobar2000, works
with any player that reads tags.

> The bot talks to you in Russian; the code, logs and this documentation are in English.

HTTP client logs are limited to warnings and errors; routine Telegram polling is silent.
Discogs uses X25519 key exchange for compatibility with network paths that stall
on hybrid post-quantum handshakes; TLS 1.3 and certificate verification remain enabled.

## Features

After processing, the bot sends the detailed log in consecutive messages. Deezer downloads show queue state and retry progress in an updated message.


**Import**
- Lossy audio is accepted as MP3 or AAC in M4A; raw AAC is rejected before editing
  files because its tags cannot follow the library conventions. It is never transcoded.
- Finds new albums in the downloads folder: `Album/`, `Artist/Album/`, multi-disc
  albums in `CD1/`, `CD2/`… sub-folders or flat with disc tags. A flat folder
  named `Artist – Album` (or `Artist - Album`) supplies both artist and title
  when audio tags do not identify them.
- Splits a whole-album image (one FLAC/APE/WAV/ALAC file + CUE sheet) into tracks,
  sample-exact at the `INDEX 01` marks; CUE sheets in UTF-8, UTF-16 or cp1251;
  several images in one folder become separate discs.
- Converts ALAC, APE, WAV and hi-res FLAC to FLAC 16 bit / 44.1 kHz (soxr VHQ
  resampling, TPDF dither); a 16/44.1 source is copied bit for bit.
- Detects lossy→lossless upconverts by spectral analysis (MP3/AAC low-pass
  cutoff) and asks what to do — with a spectrogram and *Process / Keep / Delete*
  buttons. A cutoff alone cannot identify the codec. Known low-rate sources
  are excluded from alerts caused by resampling.
- Removes non-music files (logs, cues, scans, playlists) and empty folders.

**Metadata from Discogs**
- Project policy (KISS). Once the correct release is identified, Discogs is the
  sole source of truth for catalogue metadata. Use its values when sources
  disagree and accept occasional catalogue errors. Local tags help identify the
  edition and serve as a fallback when no Discogs match can be confirmed.
- Folder prefixes such as `Artist - YYYY - Album` are removed before searching.
- Empty track titles, `Track 1` placeholders and technical labels such as `L-R 24/96000`
  are ignored when matching a release. Catalogue titles fill those tracks by position
  only when the full ordered tracklist is present and at least 80% is independently confirmed.
- Track titles, including version notes, come from the matched Discogs release.
  Store edition labels such as `(2021 Remastered Edition)` are not kept in tags
  or file names.
- Album title from the Discogs *master* release, year of the *original* release,
  genres from Discogs styles.
- Artist names spelled as the Discogs artist entity ("VIMES" → "Vimes"),
  aliases followed when the tracks agree (a store's "Carl Finlow" → "Silicon Scally").
- A release's Discogs artist name variation resolves to its artist entity in
  track and album artist tags and library folders. Distinct alias entities keep their own names.
- Transliterated Latin letters in artist names match their original spelling
  ("Trentemoller" = "Trentemøller"), including artist prefixes in album folders;
  tags and file names keep the spelling from Discogs.
- Guards against wrong matches: a release whose tracklist does not overlap
  the files (a namesake band's album) is rejected. Discogs master data defines
  album identity; a matching audio edition supplies the tracklist, so a DVD
  key release cannot rename an audio album or win on one-sided track overlap.
  The matched release supplies its master link. An independent master search
  is a fallback when release search yields no confirmed result. Edition
  scoring matches each track once and checks its order. `/fixlibrary all` does not replace
  album identity from a partial tracklist or one that strongly conflicts with
  the local track order.
- Another version of an album — *Instrumentals*, *Remixes* — stays a separate
  album even when Discogs files it under the original's master.
- Cleans messy folder names: `2013-09-02 - I Am Legion [GB - DVSNCD003] (FLAC 24-96)` → `I Am Legion`.

**Credits**
- Several artists are separate tag values (multi-value tags), joined in file
  names as "A", "A & B", "A, B & C".
- Featured guests are track artists, not part of the title:
  `The Universe (feat. Jennifer Neal)` → artists *A Guy Called Gerald; Jennifer Neal*.
- Remixers are not artists — "(X Remix)" stays in the title and X goes to `REMIXER`.
- Untangles store credits: a display string next to its guests
  (`["Noisia & Camo & Krooked", "Camo & Krooked"]`), one-value joint credits
  (`"Noisia, Calyx & TeeBee"`), duplicates spelled differently ("J P Cooper" / "JP Cooper").

**Tags written**
- Artist, title, album, album artist, date, genre, track/disc numbers and totals.
- `RELEASETYPE` (album / ep / single + compilation, soundtrack, dj-mix, remix)
  — Navidrome groups an artist's page by it; `COMPILATION=1` for Various Artists.
- ReplayGain 2.0 for FLAC: track and album gain (EBU R128, −18 LUFS) with **true** peaks,
  so a player's clipping prevention also covers inter-sample overs.
- Nothing else: no comments, no lyrics, no leftovers from the source.

**Covers**
- `Cover.jpg`, 1000×1000 JPEG, in the album folder and a copy in every disc folder
  (`CD1/`, `CD2/`…) for software that only looks next to the tracks; the same image
  embedded in every track. A disc's own cover put in its folder by hand is kept.
- The download's own art is kept when available. Deezer fills missing art for
  the exact album or supplies a larger copy of the same image. Art is never upscaled.

**Mastering passport — `/quality`**
- A named query measures only the matching albums. Cached measurements follow
  renamed tracks and refresh loudness tags without remeasuring the audio.
- Flat tops are a warning sign, not proof of audible clipping; absence of flat tops
  does not prove absence of distortion. Anton's opinions preserve this distinction.
- An album's FLAC tracks are measured and cached: DR (the TT DR Meter method of
  dr.loudness-war.info), flat tops left by hard clipping, loudness and true peak.
- A grade per album: 🟢 open, 🟡 dense or traces of clipping, 🔴 crushed master —
  shown in the import report with the worst track named.
- `/quality` lists the library's most crushed albums; `/quality <name>` shows an
  album's passport track by track.
- A download of an album already in the library is not swapped in silently:
  the bot shows both passports side by side and asks — *Replace / Keep / Delete the new one*.
- Stored in `music/.album_processor/quality.json`, never in the tags; tied to the
  audio itself (FLAC's MD5 of the decoded samples), so renames keep a passport
  and a new edition gets a new one.

**New albums — `/newreleases`**
- Checks Deezer for new **albums** by the artists in your library — not singles,
  EPs, reissues, remix or live albums, nor what you already have.
- Off by default: `/newreleases` checks now; `/newreleases daily | weekly | monthly`
  turns on automatic checks (at 10:00, `TZ`), which stay silent without news;
  `/newreleases stop` turns them off, `/newreleases status` shows the state. The
  check revisits the past 90 days to find albums added with an older release date.
- Namesakes cannot be told apart for sure (Deezer merges same-named artists),
  so the message has two parts: albums in the genre of your albums by that artist,
  and *may be a namesake* — with the reason — instead of hiding anything.

**Anton's opinion — `/opinion`** *(optional, needs a free Gemini API key)*
- The bot — Anton — gives a short verdict on an album: what its passport means
  by ear, whether another edition is worth hunting and which one, which tracks to
  check.
- Written from a dossier of facts only — tags, the passport, the album's editions,
  mastering credits and notes from Discogs — so the model does not invent remasters.
- Tailored to you: describe your gear and taste in `music/.album_processor/listener.md`.
- A *💬 album* button under every import report, or `/opinion <name>` for any album.

**Deezer — `/deezer`** *(optional, with [deezer-downloader](https://github.com/kmille/deezer-downloader))*
- `/deezer <query>` finds albums on Deezer; one tap downloads an album, waits for
  it and files it like any other download — tags, cover, ReplayGain, passport.
- Albums already in the library are marked ✅; downloading one anyway goes through
  the usual passport comparison before anything is replaced.
- `/newreleases` puts a *⬇️ download* button under every new album it finds.
- Deezer is not reachable directly from cube; `deezer-downloader` and Anton's
  container leave through the `awg2` cens tunnel (`cens-music-route.service` on
  cube, see its README). Search, cover art and downloads all depend on it.
- Deezer refuses tracks now and then: a partial download is queued again (only the
  missing tracks are fetched), up to three tries.  An album still incomplete is not
  filed: it is moved to `deezer/incomplete/`.  `/newalbum` also picks up albums downloaded through
  deezer-downloader's own web UI — but not while it is still downloading.
  Every Deezer import, including an explicit CLI path, must match the exact album's
  track count from Deezer. Incomplete folders go to `deezer/incomplete/`; unknown
  album identity or an unavailable track count blocks import and retains the source.
  Quarantined copies remain available after a later successful download.
  Album IDs and verified file snapshots are retained in jobs. Existing web downloads need their queue
  entry to identify the album. If that entry was lost on restart, download the exact
  album again through `/deezer` to establish its identity.

**Library maintenance — `/fixlibrary`**
- Checks every album against the conventions and shows a plan before touching
  anything: apply all, go through it one by one, or cancel. Planning progress is
  streamed to Telegram and container logs, including the current album and elapsed time.
- Fixes names, tag hygiene (invisible characters, genre spelling, totals),
  artist spelling across the library, covers, audio format, missing ReplayGain
  and release types. Same-title folders under another year or case are proposed
  as duplicates when their ordered track programmes match.
- `/fixlibrary all` also re-checks every album title and, when the matching
  Discogs audio edition has a complete tracklist with unique numeric positions—or a
  complete, sequential vinyl-side order—matching the library, canonicalises track
  titles and filenames by track number. The complete position map must also agree
  with established track titles, version qualifiers and available durations.
  Track performers follow the matched release credits; confirmed Discogs artist
  name variations resolve to their artist entity, while distinct alias entities remain separate.
  Spelling changes require supporting timings and agreement with the master.
  A spelling change repeated across distinct tracks signals a different transcription.
  Existing title styling is preserved when Discogs only adds capitals, spells
  out an ampersand or supplies a different apostrophe style.
  Without a confirmed catalogue match, maintenance preserves punctuation in
  the existing album tag.

**Safety**
- Imports run on a private copy in `music/.album_processor/work/`. Downloads stay
  intact until the prepared album is published by a directory rename. Allow extra
  disk space for the source and working copy. A failed publication restores the
  previous library album; a failure before publication keeps the download.
- Import records and pending decisions survive bot restarts. `/newalbum` retries
  failed preparation from the original download and finishes cleanup after an
  interrupted publication. Decisions also check that the library copies shown
  for replacement are still current.
- CLI commands that change library state share a per-library process lock, including
  manual runs. A broken album does not abort the rest of the import queue.
- Track renames reject collisions and handle swaps without overwriting audio;
  failed rename batches roll back. CUE splitting rejects duplicate tracks and
  leaves the source image intact if writing or tagging fails.
- Library plans reject stale metadata, missing tracks, path escapes and existing
  destination folders before applying changes. The plan stores the selected
  Deezer cover so application can use the exact image offline. Lossless conversion
  and renaming are handled together on a private copy. After the published album
  is verified, its temporary maintenance backup is deleted. Totals reflect the actual tracks and discs.
- An unreachable downloader is treated as potentially busy. Download completion
  is checked against distinct files actually present, not only the task's file list.
- One user only: the bot ignores everyone but `ALLOWED_ID`.
- Replaced albums and duplicates are moved to `music/.album_processor/replaced/`.
  Maintenance changes are journaled with their old values.
- Files are replaced only after the new version has been written and checked
  (conversion, CUE split, tags).

## How it works

For every album found in the downloads folder:

The following steps run on a working copy, not on the download itself.

1. **Split** a whole-album image by its CUE sheet; **convert** ALAC, APE, WAV and hi-res FLAC to FLAC 16/44.1.
2. **Upconvert check** — spectral cutoff of every track; a suspected MP3→FLAC
   is held back for your decision (`UPCONVERT_ACTION`).
3. **Identify** — artist and title from folder and tags, looked up on Discogs
   (title, original year, genre, tracklist, credits, release type), the match verified against the files.
4. **Cover** — Deezer or the download's own art, normalised and embedded.
5. **Clean** — non-music files removed.
6. **Tag and rename** every track: `NN. Artist - Title.flac`, credits resolved.
7. **ReplayGain and passport** — loudness of every track and of the album, DR and clipping (tracks measured in parallel).
8. **Move** to `music/<Album artist>/<YYYY - Album>/`. If the album is already in
   the library, the bot first shows both passports and asks (`REPLACE_ACTION`);
   a replaced copy is moved aside, not deleted.
9. **Finish** — save the result and remove the unchanged original download.
   If it has changed meanwhile, retain it and report an error for review.

The bot only starts `album_processor.py` and talks to you; all the work is
done by the `albumproc` package, which can also be used from the command line.

## Library layout

```
music/
├── Noisia/
│   ├── 2010 - Split The Atom/
│   │   ├── 01. Noisia - Split The Atom.flac
│   │   ├── …
│   │   └── Cover.jpg
│   └── 2013 - Hyenas, The Liquid/          ← joint release: first credited artist's folder
├── Some Artist/
│   └── 2001 - Double Album/
│       ├── CD1/ …                          ← multi-disc albums
│       ├── CD2/ …
│       └── Cover.jpg
└── .album_processor/                       ← journal and replaced files (hidden from players)
```

- Album folder: `YYYY - Album` with the original year; characters illegal in file names replaced.
- Artist folder: the first credited album artist ("Noisia; Mayhem" → `Noisia/`);
  a duo with its own Discogs entry keeps its own folder (`Fred V & Grafix/`).
- Tags are the source of truth: file and folder names are derived from them.

## Quick start

You need Docker, a Telegram bot token and your Telegram user ID.

1. **Create a bot** with [@BotFather](https://t.me/BotFather) (`/newbot`) and copy the token.
2. **Find your user ID**, e.g. with [@userinfobot](https://t.me/userinfobot).
3. *(Optional)* **Create a Discogs token** at
   [discogs.com/settings/developers](https://www.discogs.com/settings/developers):
   it raises the rate limit from 25 to 60 requests per minute.
4. **Get the code and configure it:**
   ```sh
   git clone https://github.com/github-ninja/album-processor.git
   cd album-processor
   cp .env.example .env
   nano .env        # BOT_TOKEN, ALLOWED_ID, DOWNLOADS_DIR, MUSIC_DIR
   ```
   In `docker-compose.yml`, set `user:` to the uid:gid that owns your music
   folders (`id -u`, `id -g`).
5. **Start it:**
   ```sh
   docker compose up -d --build
   docker compose logs -f        # "Bot started. Waiting for commands…"
   ```
6. Send `/help` to your bot.

To update: `git pull && docker compose up -d --build`.

### Configuration

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `BOT_TOKEN` | yes | — | Telegram bot token |
| `ALLOWED_ID` | yes | — | The only Telegram user ID the bot answers |
| `DOWNLOADS_PATH` | | `/mnt/data/downloads` | Downloads folder inside the container |
| `MUSIC_PATH` | | `/mnt/data/music` | Library folder inside the container |
| `DISCOGS_TOKEN` | | — | Discogs personal token (higher rate limit) |
| `UPCONVERT_ACTION` | | Bot: `ask`; CLI: `warn` | Suspected upconverts: `ask` (bot asks), `warn` (process anyway), `skip` (leave in downloads) |
| `REPLACE_ACTION` | | Bot: `ask`; CLI: `replace` | An album already in the library: `ask` (bot compares passports and asks), `replace` (swap it in) |
| `GEMINI_API_KEY` | | — | Enables Anton's opinions; free key from [aistudio.google.com](https://aistudio.google.com) |
| `GEMINI_MODEL` | | `gemini-3.6-flash` | Any Gemini text model |
| `GEMINI_FALLBACK_MODEL` | | `gemini-3.5-flash-lite` | Asked when the main model is overloaded (HTTP 503) or silent |
| `GEMINI_PROXY` | | — | Proxy for Gemini requests only, where the API is not available in your country |
| `DEEZER_DOWNLOADER_URL` | | `http://deezer-downloader:5000` | deezer-downloader's web address, as Anton's container sees it |
| `DEEZER_DOWNLOADER_DIR` | | `<downloads>/deezer` | deezer-downloader's download base, as Anton's container sees it |
| `TZ` | | UTC | Time zone for logs |

`docker-compose.yml` maps `DOWNLOADS_DIR` and `MUSIC_DIR` from `.env` to
`/downloads` and `/music` and sets the two paths accordingly.

## Deployment on cube

The working stack is `/mnt/data/docker/dockhand/stacks/Production/album-processor/`
(`compose.yaml` and `.env`), container `album-processor`, Python 3.13. The public
Dockerfile and `docker-compose.yml` above are not replacements for this deployment.
The source checkout is `/mnt/data/docker/album_processor/`: `scripts/` is mounted
at `/app`, `libs/` at `/libs`. Dependencies are installed when `/libs/.installed`
is absent; changing requirements alone does not refresh an existing `/libs`.
Assess dependency compatibility and recovery before changing that installed layer.

Mounted source edits are visible immediately to new CLI workers. The bot is a
long-running process and needs a restart to load code changes; environment changes
need container recreation, not just restart. Do not start a second production bot.
Use the root cube README's “Деплой вручную” procedure with project name
`-p album-processor`; a normal expected restart is part of the assigned service work.
Verify the applied source/dependencies and bot startup without importing real music
as a smoke test. Documentation changes require no live processing.

The downloader is `http://deezer-downloader:5000`; album downloads are under
`/mnt/data/downloads/deezer/albums/` on cube. Songs and playlists are not album inputs.
Downloader success alone does not prove completeness; preserve the retry and
`incomplete/` safeguards described in Features. Navidrome reads `/mnt/data/music`
read-only and consumes the tags and directory layout described above.

## Usage

### Bot commands

| Command | What it does |
|---|---|
| `/newalbum` | Process every new album in the downloads folder and report what was done. |
| `/fixlibrary` | Check the library, show the plan; apply all, one by one, or cancel. |
| `/fixlibrary all` | The same plus a Discogs title check of every album (slow: Discogs rate limit). |
| `/quality` | Mastering passports: the most crushed albums of the library. |
| `/quality <name>` | Passports of the albums matching the name, track by track. |
| `/newreleases` | New albums by your artists (Deezer), checked now. |
| `/newreleases daily` / `weekly` / `monthly` / `stop` / `status` | Automatic checks: turn on, off, show. Off until you turn them on. |
| `/opinion <name>` | Anton's opinion on an album: mastering and editions (needs `GEMINI_API_KEY`). |
| `/deezer <query>` | Find an album on Deezer, download and file it (needs deezer-downloader). |
| `/help` | List the commands. |

The bot fills its `/` command menu itself on start — in your chat only; no BotFather setup needed.

### Command line

The same engine without Telegram, e.g. `docker compose exec album-processor …`:

```sh
python album_processor.py                       # process all new albums in downloads
python album_processor.py "<album folder>"…     # process the given folders
python album_processor.py --fix-library [--all] --plan-out plan.json   # check, save the plan
python album_processor.py --fix-library --apply plan.json              # apply a (reviewed) plan
python album_processor.py --quality ["<name>"]                         # mastering passports
python album_processor.py --releases [check|status|daily|weekly|monthly|stop]   # new albums
```

### Recovering from a mistake

- `music/.album_processor/fixes.jsonl` — every library change with its old values.
- `music/.album_processor/replaced/<run>/` — albums and covers that were replaced.
- `music/.album_processor/quality.json` — mastering passports (rebuilt by `/quality` if lost).
- `music/.album_processor/releases.json` — new-album schedule, Deezer artist matches, albums already reported.
- `music/.album_processor/jobs/` — durable import records, decisions and matched Discogs
  release/master IDs. `/opinion` reuses this identification for matching audio;
  a search match still does not prove the exact source edition.
- `music/.album_processor/work/` — private preparation copies, including albums awaiting
  a decision. Keep/delete buttons clear the corresponding copy. Failed preparation
  is rebuilt on retry; individual conversion steps are not resumed.

Mastering passports carry an analysis version: changing the algorithm invalidates
older measurements when requested. Import results are passed to the bot as JSON,
with separate Discogs states for no match, rejected match and service failure.
If a maintenance swap is interrupted, the next CLI worker checks the pending
record in `music/.album_processor/maintenance/` and restores or finishes it. Keep
an independent backup before bulk edits and allow space for temporary copies.

After applying a reviewed `/fixlibrary` plan, generate another plan: it should
contain no remaining changes for the completed work. Bulk changes require an explicit
assignment and an agreed independent snapshot/backup; the working library is not a
test fixture. State, journals and pending replacements stay in `.album_processor/`.
Temporary maintenance backups are removed only after validating the published album;
interrupted recovery and cleanup must resume safely. This does not authorize deletion
of archived replaced editions or duplicates.

See [architecture](docs/ARCHITECTURE.md) for the data flow and recovery limits.

## Development

```
scripts/
├── bot.py                Telegram front-end: commands, buttons, spectrograms
├── album_processor.py    entry point the bot runs
├── spectrogram.py        spectrogram images for upconvert decisions
├── albumproc/
│   ├── pipeline.py       processing of new downloads
│   ├── library.py        /fixlibrary: plan and apply
│   ├── discogs.py        Discogs lookup: title, year, genre, tracklist, credits, release type
│   ├── names.py          title cleanup, naming rules, credits, fuzzy matching
│   ├── tags.py           reading and writing tags and pictures
│   ├── covers.py         Deezer covers, comparison, normalisation
│   ├── cue.py            splitting album images by CUE sheet
│   ├── audioformat.py    decoding (PyAV) and conversion to FLAC 16/44.1
│   ├── replaygain.py     EBU R128 loudness and true peaks
│   ├── quality.py        mastering passport: DR, clipping, grades, /quality
│   ├── opinion.py        Anton's opinion: dossier of facts → Gemini
│   ├── deezer_dl.py      downloads through deezer-downloader
│   ├── releases.py       new albums of the library's artists (Deezer), schedules
│   ├── upconvert.py      spectral detection of lossy sources
│   ├── files.py          filesystem helpers and the journal
│   ├── config.py         settings from environment variables
│   └── cli.py            command line
└── tests/                unit and end-to-end tests on synthetic audio, network mocked
```

Run the tests:

```sh
cd scripts
pip install -r requirements.txt
python -B -m unittest discover -s tests -t .
```

`requirements.in` lists the direct dependencies; `requirements.txt` pins the
whole tree for reproducible installs (Docker image, CI). To update: install
`requirements.in` into a fresh environment, run the tests, `pip freeze > requirements.txt`.

Dependencies: [PyAV](https://github.com/PyAV-Org/PyAV) (FFmpeg decoders and the
EBU R128 meter, bundled — no system FFmpeg needed), python-soxr, soundfile,
mutagen, NumPy, Pillow, matplotlib, requests, python-telegram-bot.

## Limitations

- One user per bot; one processing run at a time.
- Opinionated: the library is FLAC 16/44.1 with the conventions above; lossy
  files are accepted as they are, but not converted or upgraded.
- Metadata comes from Discogs: an album that Discogs does not know keeps its
  folder name, tags and year from the download.
- Discogs allows 25 (60 with a token) requests per minute; a full
  `/fixlibrary all` on a large library takes a while.

## License

[MIT](LICENSE)

# Current context — 2026-12-04

This is the single continuation document for Album Processor. The engineering review
below is preserved as historical evidence; intermediate “in progress” and “next operation”
statements are superseded by later completion entries. It describes a separate review
checkout at that time, not the current working-directory layout.

- Release 1.2.0 deployment and isolated verification were recorded on 2026-11-19;
  runtime health was not rechecked during this documentation migration.
- The 2026-11-19 catalogue policy supersedes earlier independent-source spelling
  policies: once a release is identified, Discogs is the catalogue authority.
- The last entry records a targeted plan for 12 ARTIST tags and filenames; this
  document does not confirm that plan was applied. Before continuing that work,
  establish its actual state without automatically applying a historical plan.
- On 2026-11-25, fixed flat `Artist – Album` parsing and technical audio labels
  mistaken for track titles. Missing local years no longer block exact album identity;
  placeholder-only tracks can be filled by position when at least 80% of a complete
  programme is independently confirmed. The corrected pipeline is deployed; 223 tests
  pass. Anton's `c8c75584c16b7ddefa033c1e` album was repaired through the maintenance
  journal to `Depeche Mode/2005 - Playing The Angel` with all 12 catalogue titles.
- On 2026-12-02, import title precedence and mixed-bracket edition cleanup were
  fixed after a Bluetech download kept `(2021 Remastered Edition)` in every track
  title. Import now takes the matched Discogs tracklist titles; maintenance removes
  edition noise inside a mixed bracket while keeping a real version note. The
  Bluetech album was repaired through a checked maintenance plan and the repeat
  plan is empty. Another 80 tracks in five albums (John B, The Cranberries,
  Imogen Heap, Limewax, Explosions In The Sky) still carry remaster labels;
  they were left untouched pending an explicit bulk pass.
- On 2026-12-04 `/deezer` failed because Deezer became unreachable directly from
  cube (TLS reset/timeout), not because of the bot: `deezer-downloader` returned a
  timeout and its log showed SSL errors to `api.deezer.com`. Both music containers
  are now pinned to cube's cens tunnel (`cens-music-route.service`, `awg2`). Search,
  a one-track download and Telegram `getMe` were verified through it; the test
  download was removed. The bot was restarted.
- Earlier local instructions follow cube autonomy and targeted reading. The
  2026-11-22 documentation migration changed no code, production state or media.
  No second HANDOFF is used.

## Next step

For further development, select the relevant topic below and establish whether any
recorded pending work is still current. For track artist variations, check the final
entry and current state before proposing or applying changes; retain media safeguards.

---

# Engineering review

Baseline: `fef8fd8e46e0ec8b2ab722aa4f460ebdc19f031b`, matching GitHub main and its README on 2026-11-18. Branch: `audit/engineering-review`. This checkout is separate from the production bind mount. The original checkout has an untracked local AGENTS.md.

- Read the GitHub README, local instructions, deployment files, dependency locks, earlier audit and relevant Git history.
- Baseline: 169 tests passed in 29.9 s on Python 3.13 with pinned project libraries and the container network disabled.
- Decision: retain one CLI worker, the Telegram adapter, existing domain modules and file-based state. Strengthen the two album publication paths first. Preserve old jobs and plans.
- In progress: make publication recoverable by recording archive destinations before moving any album. Then tighten source cleanup and decisions, followed by maintenance and remaining subsystems.
- Production services, credentials and media are outside the test setup.

Import changes are implemented. Archive paths are written before publication, cleanup resumes from a private sibling directory, and preview decisions are validated under the writer lock. Added fault injection after an archive rename and during source cleanup. Focused tests are running. Next operation: stage maintenance changes per album and recover pending publication under the same lock.

The 17 import job tests passed, and the initial maintenance build passed the full 175-test suite. Maintenance now writes a pending record before the album swap and keeps the original in replaced/. Added recovery tests for both sides of the swap. Next operation: verify media length and numeric measurements, then validate integration response shapes and Docker packaging.

The owner extended the review to independently verify domain decisions, with explicit false-positive and false-negative cases. Keep the current module layout, revise the Discogs selection boundary so callers can reject a candidate without terminating search, and assess audio and release heuristics against independently expected outcomes. The focused media, safety and import suite passed 80 tests before the integration changes.

The domain pass found one-to-many Discogs track matches, early termination after a rejected result, release keywords used out of context, and false spectral positives caused by resampling. Changes now cover these cases, distinct same-title albums in maintenance, and invalid integration responses. The source fixtures are being extended with correct catalog/programme data and negative controls. The public Deezer API returned Daft Punk's Discovery as a 14-track album. Unauthenticated Discogs timed out with both transport options. A Docker build reached PyPI and is downloading pinned wheels.

Architecture and the functional audit are documented in docs/. The baseline failed all nine independently selected comparison tests. The revised suite passed 200 tests before the final silence/ReplayGain check. Compose configuration and dependency integrity passed. Next operation: run the full suite on the final built image, smoke-test the CLI and runtime user with isolated volumes, then commit the branch. The first build is downloading Pillow after successful acquisition of PyAV, Matplotlib and NumPy.

The complete 202-test suite passed from commit 0b5c0f1. A final callback trace found that Telegram's short key still omitted the compared library snapshot. The fix includes that snapshot in the key so a refreshed preview cannot revive the previous button. A dedicated unit test covers both keys. The initial image build is finishing the remaining wheels.

## Final verification

- Built the public Dockerfile with the pinned dependencies and the final source tree (image ID starts with `314f3bf84c7e`).
- Ran the complete suite in the built image and with networking disabled. All 203 tests passed in 39.1 s. `pip check` passed.
- The disposable container ran with init, UID/GID 1000, writable synthetic media mounts and the correct Europe/Moscow offset. CLI smoke checks passed for help, maintenance planning and application, release status, quality and empty import discovery.
- Public Compose configuration validation and `git diff --check` passed. The code is in commits `0b5c0f1` and `d2b2e1e`.
- Production still uses the original checkout. Live Telegram, Gemini, downloader and Discogs checks remain outside this verification. The public Deezer metadata probe succeeded. The functional audit records the decision benchmarks and remaining limits.

## Follow-up: live library plan review

- Production baseline `fef8fd8`, audit branch baseline `1d9a7af`. The full production planner is running against a read-only bind mount in a disposable container. Discogs responded through the bot's existing network route. Responses and private review artifacts are kept outside the repository.
- The first proposals include case-only and competing catalogue spellings. Compare an independent label source when the editions disagree. Check album identity, local audio programme, path collisions, tag coherence, covers, conversion and gain separately.
- Next operation: classify the baseline proposals, patch confirmed policy errors in the responsible module, replay the same responses and verify the fixes.

Live audit replies showed that fully populated Discogs track positions could still import names from a different edition. Existing album tags also lost meaningful punctuation through the download-folder parser. Maintenance now preserves local album punctuation on an unverified match and checks the complete positional programme before accepting catalogue track titles and credits. Discogs follows the verified release's master link, uses master search as fallback and avoids a second lookup for supplemental metadata during the full check. The targeted pre-change and post-change samples share the captured API responses. The optimized full run is active with a single live caller.

Independent source checks confirmed the need to distinguish catalogue editing from release metadata. Discogs applies standard title casing (the Warp release keeps the lower-case styling). A CD and a current digital edition of the same album carry different text, and their timings separate the editions in the library. Spelling changes now require timing agreement and corroboration from the master response already fetched. Position-validated credits stay attached to the relevant track. Sample replay preserves the affected existing titles while retaining independently confirmed corrections.

The live run reached 170 of 468 albums. A recorded release response contained null format descriptions. The client now treats absent optional collections as empty, so this valid audio edition stays in consideration without repeated candidate requests. The focused regressions and earlier full suite passed. The final replay is queued after the live run and only requests data missing from the captured response set.

The full audit has passed 290 albums without an HTTP 429. A confirmed maintenance gap remains: applying a reviewed cover plan fetches the artwork again, so the selected image can change between review and application. Record the image digest in the plan and verify the selected bytes on the staged copy before publication. Test both changed and unavailable artwork on synthetic albums. Also check cross-album destination collisions in the final audit output.

The staged cover verification now binds application to the planned JPEG digest. A synthetic test rejected both a different Deezer image and a missing response without writing the source album. The same plan applied successfully when the approved image was available. The complete 212-test suite passed on Python 3.13 with pinned dependencies and networking disabled. The full catalogue pass continues before the cached replay.

A label catalogue confirmed a case-only album rename was generated from Discogs title-case conventions. Albums and tracks now use the same title styling rule. Previously accepted corrections with substantive spelling or year differences still take effect. The next replay will verify both on the same library snapshot.

The same styling pass also found catalogue entries with an acute accent used as an apostrophe, capitalization added to only one word, and alternate apostrophe typography. Preserve already valid typography while allowing a real correction such as an acute accent replaced with an apostrophe. The track and album code use the same rule. Official artist or label material confirms both positive and negative cases.

The rehearsal caught eight incorrect spellings on an album whose cassette and master responses shared the same catalogue transcription. A contemporary track list supports the library's original spellings. Treat a repeated word replacement across distinct tracks as evidence of a parallel transcription and suppress that edition's spelling edits. Isolated spelling errors still use programme, timing and master evidence. Add a regression covering both the repeated pattern and the unrelated misspelling from the same candidate.

The original CD back cover independently confirms the transcription mismatch. The cached CLI replay preserved the eight original titles and kept the positive spelling benchmarks. The full suite exposed a vinyl-position fixture that intentionally reused the same misspelling on every track. The fixture now uses three distinct typos to keep measuring out-of-order vinyl positions, and the new transcription test covers repeated differences separately.

The full suite now passes all 214 tests in the rebuilt public Docker image with networking disabled. Image dependencies, CLI help and the Compose structure passed validation. An isolated CLI replay against the read-only library reached the normal lock and dispatch path by mounting a separate temporary state directory. A live artwork upgrade was verified against the current local image: thumbnail correlation 0.990119, 500×500 to 1000×1000. The full live pass is past 430 albums and the final CLI replay is queued.

The final replay also retains the Discogs client status in maintenance: a service failure is reported as an incomplete check and a rejected candidate is distinct from an empty result. This reuses the existing lookup contract without adding a request. Local planning still completes.

The 468-album live scan completed without HTTP 429. The first complete replay identified a credit provenance issue in the captured release: the artist profile name and the actual printed credit are distinct fields. The Discogs adapter now uses the edition's artist name variation in track credits, guests and remixers, while retaining the primary name for album identity. This needs no additional query. Replay the same catalogue data once more after validating the change.

The rehearsal returned two different JPEG digests for the same visually matching cover on separate Deezer lookups. A digest check alone would prevent that unsafe replacement but force a new plan. Store the approved Deezer JPEG in the plan, verify its digest and apply it offline. Keep image bytes out of the journal. Local artwork is read from the already validated source snapshot. Retain the verification path for legacy plans.

The last cached replay exposed duplicate guest credits when a release-specific variant was applied to a supplementary role. Keep the artist variation for the edition's track performers, and the existing canonical names for guest and remix roles. One journal representation now also removes raw JPEG data from both success and failure records. The focused suite passed 29 tests. Replay the final planner with cached Discogs replies and the captured Deezer JPEG, then compare every proposal against its read-only source.

## Live maintenance verification complete

- The authenticated catalogue pass processed 468 albums with no HTTP 429. The final exact CLI replay used 2,118 exact Discogs responses and 15 compatible cached responses, with zero external requests. The originally selected Deezer JPEG was replayed with the network disabled.
- The first full pass proposed changes for 149 albums. The final plan proposes 63. It contains six album identity/path changes, 204 individual tag-field updates, 95 track renames and one artwork upgrade. No duplicates, conversion work or ReplayGain recalculation were proposed.
- A read-only verifier compared every affected album with its source snapshot and every recorded old tag with its file. It checked the generated filenames, case-insensitive destination collisions, per-disc counts and the saved JPEG digest. The upgraded cover matches the existing artwork and increases resolution from 500×500 to 1000×1000.
- The final public image built with the pinned dependency layer. All 217 tests passed with networking unavailable. Compose structure, CLI help, dependency integrity and the Git whitespace check passed.
- The reviewed files and captured responses stayed outside the public repository. The active deployment and media were left as observed. The plan is a preview; all application tests used synthetic media. Published release dates may disagree with Discogs where its catalogue lacks an original release.

## Catalogue policy clarified on 2026-11-19

The owner confirmed that Discogs is the sole authority for catalogue metadata after the release has been identified. Occasional catalogue errors are an accepted tradeoff for a single source. Future implementation decisions must follow this policy. The clarification updates the project documentation and records the distinction between release identification and metadata authority.

## Release preparation on 2026-11-19

The owner requested promotion to GitHub and replacement of the active bot. The production baseline is `9871ee3` and the reviewed source is `70e98db`. The integration branch includes both. The container bind-mounts the production checkout's scripts directory. The current dependency lock, reviewed dependency lock and installed marker match. The production lock was free and there was no pending maintenance publication at preflight. Build and test the merged source in isolation, then recheck the lock immediately before deployment.

Release 1.2.0 is live. The GitHub release points to `53daca5`. GitHub Actions and all 217 isolated Docker tests passed. The public Compose configuration, dependency check and CLI help passed. The existing cube container restarted with that code at 04:50 Moscow time and initialized Telegram polling. The mounted bot hash matched the deployment, and all 44 sampled persistent state files matched their pre-deployment hashes. The prior versions remain available in Git history.

## Discogs artist variations

On 2026-11-19, Discogs identified the credited name Carl Finlow as an artist name variation of Carl A. Finlow, artist ID 13320. Import and full maintenance now resolve variations supplied by the matching release to its artist entity, keeping distinct alias entities separate. The read-only plan for Plasmoids proposes Carl A. Finlow / 2023 - Plasmoids, with the album-artist tags and missing genre updated. Synthetic maintenance verifies publication and the original archive.

## Maintenance backup cleanup

The owner requested removal of temporary backups after successful operations and explicitly authorized deleting the previous Plasmoids backup. Its 12 audio identities were verified against the published album before removal. New maintenance transactions remove their temporary backup only after validating the published manifest. The pending record remains until cleanup finishes and legacy pending records retain their earlier behavior. Replaced editions and duplicates continue to be archived.

## Track artist variations

The owner observed separate artist entries in a Subsonic client because Plasmoids retained its release-specific ARTIST variation after ALBUMARTIST was canonicalized. Import and full maintenance now resolve confirmed release artist variations in both fields, retaining other artist credits and separate Discogs alias entities. The targeted plan changes 12 track artist tags and corresponding filenames.

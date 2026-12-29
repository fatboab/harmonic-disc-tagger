# Changelog

All notable changes to harmonic-disc-tagger are documented here.

Versioning follows [Semantic Versioning](https://semver.org/): MAJOR.MINOR.PATCH.
Format inspired by [Keep a Changelog](https://keepachangelog.com/).

---

## [2.20.0] — Allow complete tagging files without a Discogs release ID

Some discs (private pressings, CD-Rs, small-label releases) aren't on
Discogs, so they have no release ID. Their tags can still be written by hand
in a complete `.music-tags.yaml`, but `apply` refused to use it and wrongly
reported "Tags not yet generated". `apply` never needed the ID: only
`generate` uses it, to fetch the release.

### Changed
- `readTaggingFile()` (`src/filesystem.ts`) no longer rejects a
  `.music-tags.yaml` that has no `_discogsReleaseId`, provided `album` and
  `discs` are already filled in. This lets `apply` tag releases that aren't
  on Discogs yet. A stub with no ID is still rejected, and
  `generate --force` still requires one.
- `_discogsReleaseId` and `DISCOGSURL` are now optional in `src/types.ts`.

---

## [2.19.2] — Fix: Discogs Index Track sub_tracks were silently dropped

### Fixed
- `pruneReleaseForPrompt()` (`src/discogs.ts`) discarded a tracklist
  entry's `sub_tracks` array entirely before building the `generate`
  prompt. For a classical release using Discogs' standard "Index Track"
  structure (a multi-movement work whose real per-movement position,
  title, and duration live in a nested `sub_tracks` array, per Discogs'
  own RSG §12.13.1), Claude only ever saw the index entry itself — which
  typically has a blank position and no duration — and reported it as a
  release with no per-track Discogs data, even when the movement-level
  data was fully present and correctly entered on Discogs. This produced
  spurious `CRITICAL`/`REVIEW` warnings claiming "no individual track
  positions" or "no sub-tracks" on releases that, in fact, had complete
  per-movement metadata.
- `pruneReleaseForPrompt()` is now recursive: each tracklist entry's
  `sub_tracks` (if present) are pruned and preserved the same way as
  top-level tracks, so Claude receives the real position/title/duration
  for every movement.
- Added the `sub_tracks` field to the `DiscogsTrack` type.
- The Claude system prompt now explicitly explains Index Track /
  sub_tracks structure: use each sub_track's own position/title/duration
  rather than inferring movement data from ripped filenames when Discogs
  already supplies it, and reserve the "no track-level data" warning for
  index entries that genuinely have no sub_tracks at all.
- Root-caused and verified against a real release
  (`_discogsReleaseId: 38299698`, Berlioz/Scottish Chamber Orchestra/
  Ticciati/Cargill) that surfaced this bug in practice: confirmed via the
  release's own rendered tracklist that all 9 movements have real
  Discogs-sourced positions and durations, reconstructed the release's
  raw tracklist shape as a test fixture, and confirmed the fix recovers
  all 9 sub_tracks across all 3 works where the previous code recovered
  zero.

---

## [2.19.3] — Fix: album-level extraartist scope wasn't authorized to exclude musically-impossible tracks, and warning wording was backwards

### Fixed
- The system prompt's rule for album-level extraartist scope only named
  one exception ("a track has its own conflicting credit"). It didn't
  explicitly authorize excluding a credit from a track where the role is
  musically impossible — e.g. a vocal credit on a known purely
  instrumental excerpt bundled alongside vocal works on the same release.
  In practice this was still happening (correctly), but the resulting
  `[REVIEW]` warning described it backwards: it framed the credit's
  presence on every *other* track as "assumed" or "inferred rather than
  confirmed," when an unscoped album-level Discogs credit is in fact an
  explicit, documented assertion that it applies to every track (see
  `DiscogsArtist.tracks` in `discogs.ts`: an empty string means "all
  tracks," not "unspecified"). The exclusion is the actual judgement
  call, not the inclusion — the warning should say so.
- System prompt now names the musically-impossible case as a second,
  explicit exception alongside a conflicting track-level credit, and
  gives a worked wrong/right example of how the resulting warning should
  be phrased, so future warnings correctly identify the exclusion (not
  the routine inclusion) as the thing being decided.
- Surfaced by the same release as [2.19.2]'s sub_tracks fix
  (`_discogsReleaseId: 38299698`): Karen Cargill's album-level "Mezzo-
  soprano Vocals" credit was correctly excluded from the purely
  orchestral Roméo & Juliette excerpt, but the warning text mischaracterized
  that as an inference rather than a deliberate, data-justified override.
- `Music-Tagging-Guide.md` updated with the same decision (handed back to
  the user separately, as this file isn't part of this repo).

---

## [2.19.5] — Fix: unescaped quotes in classical work nicknames broke JSON parsing

### Fixed
- Claude's raw `generate` response would occasionally be syntactically
  invalid JSON: a classical work's quoted nickname (e.g. Symphony No. 1
  `"Winter Dreams"`) embedded in a `GROUP` or `TITLE` value with its inner
  quotes left unescaped, which breaks JSON string syntax at exactly that
  point. Both existing fallback layers (parse-as-is, then extract-outer-
  braces) failed identically, since the extracted text has the same
  genuine syntax error, not just extra surrounding text — the album
  failed outright with a raw JSON dump and no automatic recovery.
- Added [`jsonrepair`](https://github.com/josdejong/jsonrepair) as a third
  fallback layer, tried only after both existing attempts fail. Verified
  against a real captured failure (Tchaikovsky Symphonies 1–3/Karajan,
  `_discogsReleaseId: 9895600`): all 13 affected `GROUP` values across 3
  works recovered correctly, embedded quotes intact.
- The system prompt now explicitly instructs escaping quotes inside JSON
  string values, with a worked wrong/right example using this exact
  failure pattern — the intent is to make this fix mostly unnecessary in
  practice; the `jsonrepair` layer exists as a safety net for when the
  instruction still isn't followed.
- A repair via this new layer is flagged with a `[CRITICAL]` warning
  distinct from the existing "extra text around the JSON" `[REVIEW]`
  warning — repairing a genuine syntax error is a more speculative
  reconstruction than just stripping surrounding prose, and deserves a
  closer look even though it succeeded.
- `parseTaggingResponse()` extracted out of `generateTagsWithClaude()`
  into its own exported, pure function specifically so this fallback
  chain could be unit-tested directly against a real captured failure
  rather than only being exercisable via a live API call. Verified with
  a test fixture built from the actual raw response that surfaced this
  bug, confirming end-to-end recovery of the correct `_warnings` and all
  `GROUP` values.
- README's `[CRITICAL]` severity section gets a third documented case for
  this, plus a new "Automatic JSON repair" note explaining what the
  resulting warning means and when it's worth a closer look.

---

## [2.19.4] — Document the per-artist "tracks" field generally

### Added
- [2.19.3] fixed album-level credit scope specifically for the case where
  a blank `tracks` field needs a musically-motivated exception. This adds
  the more general piece that fix didn't cover: the `tracks` field exists
  on every `extraartists` entry (release-level or per-track), uses a
  comma/range syntax (e.g. `"1, 3, 5 to 7"`), and when it's **populated**,
  it's authoritative — apply the credit only to those listed positions,
  no judgement call needed. Previously the prompt said nothing about this
  syntax at all, so a populated `tracks` field had no explicit instruction
  telling Claude to actually parse and use it.
- Deliberately does not repeat [2.19.3]'s blank-field reasoning or worked
  example — it's cross-referenced instead, to avoid two slightly
  different restatements of the same rule sitting in the same prompt.
- This version's original scope also included the blank-field case, but
  it was found to substantially duplicate [2.19.3] (both were written
  independently against the same release and landed on the same
  conclusion) — see [2.19.3]'s CHANGELOG entry and the repo history
  around PRs #23–#26 for how that duplication happened and was resolved.
  This entry covers only what's left after removing that overlap.

---

## [2.19.1] — Add CONTRIBUTING.md

### Added
- `CONTRIBUTING.md` records the development workflow that had previously
  only existed as conversational agreement within individual chat
  sessions: one branch per task, semver bump per merge, PRs merged only
  on explicit approval, README/CHANGELOG kept in sync, tagging decisions
  recorded in `Music-Tagging-Guide.md`, and the practical mechanics of
  working with this repo's GitHub remote from a Claude session (token
  handling, no `gh` CLI, sandbox resets between sessions).
- Documentation/process-only change with no effect on tool behaviour —
  patch version bump per the versioning rule this file itself documents.

### Changed
- README gets a short "Contributing" section pointing to the new file.

---

## [2.19.0] — GROUP must span disc boundaries for cross-disc works

### Changed
- The Claude system prompt now explicitly instructs that a `GROUP` value
  must be identical across every movement of a work, even when that work
  is split across two or more physical discs (e.g. a 3-act opera ripped
  as Disc 1 = Act I, Disc 2 = Acts II–III). Previously the system prompt
  only ever illustrated `GROUP` with single-disc worked examples, leaving
  the cross-disc case unstated rather than explicitly correct or
  incorrect.
- This is a system-prompt-only change — nothing in the data model or
  `apply`/`tag` code ties `GROUP` to a disc boundary; `GROUP` has always
  been a plain per-track string with no disc scoping, and `generate`
  already sends the full multi-disc tracklist and folder structure to
  Claude in a single call. The gap being closed is a prompt-instruction
  gap (relying on the model inferring the right behaviour unprompted),
  not a code limitation.
- `Music-Tagging-Guide.md` updated with the same decision under
  "Movements and works — `GROUP`", including a worked example, per this
  project's convention that tagging decisions live in the guide.

---

## [2.18.0] — Per-disc cover art override

### Added
- `apply` (and `tag`) now resolve cover art **per disc** rather than once
  for the whole album. Each disc folder is checked first for its own local
  `cover.jpg`/`.jpeg`/`.png`/`.gif`/`.bmp`/`.webp`; if found, it's applied
  only to that disc's tracks. A disc without its own cover falls back to
  the album-level `cover.*` file, and if neither exists, to the downloaded
  Discogs `coverArtUrl`, exactly as before. This is aimed at large box sets
  where individual discs have distinct booklet artwork, rather than one
  cover for the whole release.
- The Discogs-downloaded fallback continues to be resolved and cached to
  disk once, at the album level, never per disc — a release only ever has
  one Discogs cover image, so there's nothing disc-specific to download.

### Changed
- README's "Folder structure" and cover art notes updated with a worked
  multi-disc example showing a disc-level override alongside an
  album-level fallback, and the resolution order is now stated explicitly
  as per-disc rather than per-album.
- Previously (documented as a known limitation since v2.13.0), a
  `cover.jpg` placed inside an individual disc subfolder was silently
  ignored — every disc used the single album-level cover regardless. That
  limitation is now resolved.

---

## [2.17.0] — CRITICAL now also covers structural Discogs data errors

### Changed
- `[CRITICAL]` was previously reserved only for suspected wrong-release
  cases (Discogs data and ripped files not corresponding at all). It now
  also covers a second, distinct situation: a genuine *structural* error
  in Discogs' own data on a release that otherwise is the right one — a
  track position that's malformed or doesn't fit the disc/track numbering
  pattern the rest of the release follows, where the actual track mapping
  had to be reconstructed from file evidence rather than just normalising
  a title. Previously this landed as `[REVIEW]`, several notches down from
  the routine ambiguity it was sitting alongside, and so didn't surface in
  the end-of-run "needs attention" section even though it represented a
  genuine error in Discogs' database worth going to correct there.
- The distinction from routine `[REVIEW]`-level Discogs quirks (spelling
  fixes, bracket-vs-parenthesis title differences, capitalisation) is
  precise and deliberately narrow: it's not "did I find any discrepancy in
  the Discogs data" (common, usually routine) but "did I have to
  reconstruct structural information — which track something actually is
  — because Discogs' stated position/structure doesn't make sense on its
  own." The system prompt now gives a real worked contrast — a malformed
  track position (`[CRITICAL]`) side by side with a bracket/spelling
  difference on the very same release (`[REVIEW]`) — so the boundary is
  concrete rather than left to interpretation.
- This is a system-prompt-only change; the severity-tier mechanism itself,
  the deterministic disc-correction backstop, and the end-of-run "needs
  attention" summary (all from v2.16.0) required no changes to pick this
  up — any `[CRITICAL]` warning already surfaces automatically.

---

## [2.16.1] — Raise output token ceiling to the model's actual maximum

### Fixed
- `generate` failed with a token-limit truncation error on Tavener's *The
  Veil of the Temple* (an 8-disc choral work with a large cast) — the
  second time this class of failure has been hit on a real release, having
  previously been raised from 8,192 to 32,000 after the same failure on a
  large-ensemble jazz recording. Rather than pick another "generous" number
  that might need raising a third time, `MAX_OUTPUT_TOKENS` is now set
  directly to `claude-sonnet-4-6`'s actual maximum of 128,000 tokens on the
  standard Messages API. There's no cost or latency downside to a high
  declared ceiling that goes unused — billing is for tokens actually
  generated, and a response that finishes early stops early regardless of
  the ceiling. Tag generation already uses the SDK's streaming API (added
  in v2.12.1), so raising this further doesn't reintroduce the "Streaming
  is required for operations that may take longer than 10 minutes"
  restriction — that only applies to non-streaming requests.
- The truncation error message no longer suggests "raise MAX_OUTPUT_TOKENS
  further", since that's no longer valid advice at the model's true
  ceiling — it now explains that a response still being cut off at 128,000
  tokens is a genuinely exceptional case, and to check whether a newer or
  higher-ceiling model is available.

---

## [2.16.0] — Warning severity hierarchy and end-of-run "needs attention" summary

### Added
- Every warning now carries a `[CRITICAL]` or `[REVIEW]` severity prefix.
  `[REVIEW]` covers routine judgement calls, minor corrections, and —
  explicitly — the normal case of Discogs grouping multiple movements or
  songs under one index entry (very common on classical releases, and not
  itself a sign anything is wrong). `[CRITICAL]` is reserved for when the
  Discogs data and the ripped files don't genuinely correspond — the
  signal is whether content can actually be correlated, not the raw track
  count difference, since large count mismatches are routine and expected
  for classical box sets/song cycles. The system prompt defines both tiers
  precisely, using a real 28-Discogs-tracks-vs-53-ripped-files case (a
  wrong `_discogsReleaseId`) as the canonical `[CRITICAL]` example, and
  explicitly contrasts it against legitimate movement/cycle grouping to
  prevent over-flagging.
- End-of-run **"NEEDS ATTENTION"** section, listing hard failures and
  `[CRITICAL]`-flagged albums by folder path, printed once at the very end
  of a batch run regardless of how many albums were processed. Previously
  the summary only gave bare counts (`1 failed`, `609 warning(s) flagged`)
  with no way to identify which specific album(s) needed a look, short of
  scrolling back through the entire run's output — impractical on a
  145-album batch. Failures and `[CRITICAL]` warnings are listed
  separately, since a failure needs re-running while a `[CRITICAL]`
  warning means the album *was* tagged but needs review (and quite
  possibly a corrected `_discogsReleaseId` and re-run).
- Deterministic disc-reference correction for any warning that names a
  specific disc and filename. Rather than rely solely on the model
  correctly self-checking (the same precision instruction added in
  v2.9.0 had already proven not 100% reliable — the identical class of
  error recurred on a 3-disc, 58-track release), the filename named in
  a warning is now cross-checked against the actual known folder
  structure in code, and the disc reference is corrected automatically
  if it's wrong. This doesn't depend on the model getting it right at
  all — the tool already knows with certainty which disc every file is
  actually in. A corrected warning gets a `[disc reference
  auto-corrected: ...]` note appended so the correction itself is visible.

### Changed
- `processAlbum()` and `printWarnings()` now return structured outcomes
  (warning count + list of CRITICAL warnings) rather than a bare count, so
  the main run loop can track and report flagged/failed albums by path.
- README's "Data-quality warnings" section rewritten to document the
  severity tiers, the end-of-run summary format, and the disc-correction
  backstop.

---

## [2.15.0] — Detect Discogs master release IDs pasted by mistake

### Added
- `_discogsReleaseId` pointing to a Discogs **master release** (from a
  `discogs.com/master/...` URL) rather than a specific release (from a
  `discogs.com/release/...` URL) is now detected and reported with a
  specific, actionable error, rather than a bare "not found". Master and
  release IDs are separate, unrelated numbering sequences on Discogs — a
  master groups together every pressing/version of an album and has no
  tracklist, credits, or catalogue number of its own, so it can't be
  tagged directly. The error names the master's actual title, links to
  its version list, and explains that a specific release ID needs to be
  picked from there instead.
- The check only runs as a diagnostic when a release fetch returns
  HTTP 404 — it costs nothing on the normal path where the ID is already
  correct, and only fires the extra lookup at the moment something has
  already gone wrong, when the extra clarity is actually useful.
- Known limitation, documented rather than silently assumed away: if a
  master ID happens to *coincidentally* also be a valid (but unrelated)
  release ID — master and release IDs are independent sequences, so this
  is possible in principle, if unlikely — the release fetch would succeed
  with the wrong data and this check would never fire, since there'd be no
  404 to trigger it. This case can't be distinguished from a correctly
  specified release ID using the ID alone.
- README updated with a worked example distinguishing `/release/` URLs
  from `/master/` URLs, and how to find the right release ID from a
  master's "Versions" tab.

---

## [2.14.1] — Retry transient network/DNS errors, not just HTTP failures

### Fixed
- `generate` would fail an album outright on a transient DNS/network error
  (e.g. `getaddrinfo EAI_AGAIN api.discogs.com`) without retrying, even
  though the v2.14.0 retry logic was specifically built for transient
  failures. Root cause: `isRetryableError()` only recognised HTTP-level
  failures (5xx status codes, 429 rate limiting) via message pattern
  matching. A DNS resolution failure happens before any HTTP request is
  even sent — it has no HTTP status code at all, so it never matched and
  was never retried, going straight to a hard per-album failure instead.
  Observed as five consecutive album failures during a 120-album batch run
  once the local network had a brief hiccup.
- `isRetryableError()` now also checks the error's `.code` property against
  a set of known transient Node.js network error codes (`EAI_AGAIN`,
  `ENOTFOUND`, `ECONNRESET`, `ECONNREFUSED`, `ETIMEDOUT`, `ENETUNREACH`,
  `EHOSTUNREACH`, `EPIPE`), with a message-substring fallback in case
  `.code` isn't present for some reason. These errors are passed through
  unwrapped from the request/response error handlers, so `.code` survives
  intact all the way to the retry check.
- Increased `MAX_RETRIES` from 3 to 4 (delays: 1s, 2s, 4s between attempts,
  ~7 seconds total), giving genuinely transient conditions — DNS blips in
  particular — a little more room to clear before giving up on an album.

---

## [2.14.0] — Fix whole-process crash on transient Discogs errors

### Fixed
- A transient Discogs API error (a 500 Internal Server Error, or 429 rate
  limiting) could crash the **entire batch run**, not just the one album
  being processed at the time — observed mid-run on album 9 of 120, with
  the remaining 111 albums never attempted. Root cause: the `disconnect`
  npm client, used for Discogs API requests, has a real bug — on a non-2xx
  response with a non-JSON body (a plain-text "Internal Server Error" is
  not JSON), it still unconditionally calls `JSON.parse()` on the raw
  response body inside its own internal handler. That parse failure throws
  synchronously inside a Node.js stream `'end'` event callback, several
  stack frames away from any of this tool's own code. A JavaScript
  `try/catch` (or a Promise's reject path) can only catch exceptions
  raised within the code path it's actually watching — it cannot intercept
  an exception thrown inside an unrelated async callback deep inside a
  dependency's internals. The result was an uncaught exception that
  crashed the whole Node.js process, completely bypassing the per-album
  `try/catch` in `index.ts` that has correctly handled every other class
  of per-album failure throughout this project's history.
- `fetchDiscogsRelease()` now makes the Discogs API request directly over
  HTTPS instead of going through `disconnect`, replicating the exact same
  endpoint, headers, and authentication `disconnect` used. This puts
  status-code checking and JSON parsing fully under this tool's own
  control: the HTTP status is checked before any parsing is attempted, and
  `JSON.parse()` is wrapped in a `try/catch` regardless of status code, so
  any malformed or unexpected response body becomes an ordinary rejected
  Promise — caught by the existing per-album error handling exactly like
  every other failure mode, rather than escaping it entirely.
- Added retry with exponential backoff (1s, 2s, 4s; 3 attempts total) for
  the specific failure modes that are genuinely transient: 5xx responses,
  429 rate limiting, and JSON parse failures (often a symptom of the same
  underlying transient condition). A problem with one album's Discogs data
  no longer risks the rest of a large batch run.
- Removed the `disconnect` npm dependency entirely — it was only ever used
  for this one call, which is now a self-contained direct HTTPS request
  using the same pattern already used for cover art downloads.

---

## [2.13.0] — Save downloaded cover art to disk; fix embedded MIME type

### Added
- When cover art is downloaded from Discogs (i.e. no local `cover.*` file
  already existed in the album folder), it's now also written to disk as
  `cover.<ext>` — for media servers that look for a cover file on disk
  rather than reading embedded FLAC art (Plex, Jellyfin, Kodi, and others).
  The extension is derived from the image's actual detected format, not
  assumed. This also means the next `apply` run on that album finds the
  local file and skips downloading from Discogs entirely — the first
  successful download effectively becomes a permanent local cache.
- `detectImageType()` in `tagger.ts`, which identifies an image's real
  format (JPEG/PNG/GIF/BMP/WEBP) from its magic bytes rather than trusting
  a URL's apparent extension or a Content-Type header (some CDNs get this
  wrong). Used both for the new disk-write feature and for embedding.

### Fixed
- `applyCoverArt()` previously hardcoded every embedded picture as
  `image/jpeg` regardless of the image's actual format — harmless for
  Discogs art (which is virtually always JPEG) but would have mislabeled
  a local `cover.png` or similar if one were ever used. Now uses the
  detected MIME type.
- README corrected: it previously claimed a `cover.jpg` placed inside an
  individual disc subfolder of a multi-disc release would override the
  album-level cover for that disc. This was never actually implemented —
  `findLocalCoverArt()` only ever checks the album folder. The README now
  states the real behaviour (one shared cover for the whole release)
  rather than a feature that didn't exist.

---

## [2.12.1] — Fix "Streaming is required" error introduced by v2.12.0

### Fixed
- Raising `MAX_OUTPUT_TOKENS` to 32,000 in v2.12.0 introduced a new failure:
  `generate` would immediately fail with "Streaming is required for
  operations that may take longer than 10 minutes" before even reaching
  the Discogs/Claude calls. This is a client-side safety check built into
  `@anthropic-ai/sdk` — it refuses to run a plain non-streaming request
  when it calculates, from `max_tokens`, that the request could exceed 10
  minutes, and 32,000 crosses that threshold. Switched tag generation from
  `client.messages.create()` to `client.messages.stream()` with
  `.finalMessage()`, which waits for the complete response exactly like
  `.create()` did (no incremental/partial handling was needed or added)
  but isn't subject to the same duration restriction. `usage`,
  `stop_reason`, and `content` all behave identically to before, so no
  other code needed to change.

---

## [2.12.0] — Fix response truncation on large/heavily-credited releases

### Fixed
- `generate` could fail with a confusing "Claude returned invalid JSON, and
  fallback extraction also failed" error on releases with unusually large
  ensembles and/or many tracks (e.g. a big-band jazz session with ~20
  credited musicians across 15+ tracks). Root cause: `max_tokens` was set
  to 8,192, far below what such a release actually needs. Every track
  requires its own complete, independent tag set — there's no way to
  "inherit" a shared performer list across tracks at the file-tagging
  level — so a large ensemble's full `PERFORMER`/`PERFORMERSORT` list gets
  repeated near-verbatim on every single track, and this scales with track
  count. The response was being cut off mid-generation, mid-JSON-string,
  well before completion. `claude-sonnet-4-6` actually supports up to
  128,000 output tokens on the standard Messages API; `max_tokens` is now
  set to 32,000 — a generous ceiling comfortably clear of what any
  realistic release should need, without approaching the model's actual
  limit unnecessarily.
- Added explicit `stop_reason === 'max_tokens'` detection immediately
  after the API call, before any JSON parsing is attempted. If a response
  is ever still truncated despite the higher ceiling, the tool now fails
  with a specific, immediately actionable error identifying it as a
  token-limit truncation (including how many output tokens were actually
  generated and where to raise the limit further), rather than a generic
  JSON parse failure that requires manually inspecting the raw response
  to work out what happened.

---

## [2.11.0] — Prompt caching and Discogs payload pruning

### Added
- Prompt caching for the system prompt. The full tagging conventions
  (~5,500 tokens) are identical on every call, so they're now marked with
  an explicit `cache_control` breakpoint. Only the first call in a session
  pays full input-token price for it; subsequent calls within the 5-minute
  cache window read it back at roughly 10% of the normal cost. An explicit
  breakpoint on the system block is required here rather than automatic
  caching — automatic caching would place the breakpoint on the user
  message instead, which is different (and therefore uncacheable) on
  every single call, since it embeds that album's specific Discogs data.
- `pruneReleaseForPrompt()` in `discogs.ts`, which strips the Discogs
  release object down to only the fields the tagging conventions actually
  use before it's sent to Claude. The raw API response carries far more
  than the code's `DiscogsRelease` TypeScript interface implies — since
  TypeScript types don't remove fields at runtime, the object returned by
  `db.getRelease()` still includes community stats, every image variant,
  video links, and a full `resource_url` on every artist credit (repeated
  per track on long tracklists). The Discogs JSON is also now serialized
  compactly rather than pretty-printed. This payload is different for
  every album and can never benefit from caching, so trimming it is the
  more impactful lever for the part of the input cost that's billed fresh
  on every single call.
- `--verbose` now prints a per-album token breakdown (new / cached-read /
  cached-write / output), so cache effectiveness is directly visible while
  running a batch.

### Notes
- Batching multiple albums into a single API call was considered and
  rejected in favour of the above: it would raise the blast radius of a
  malformed response (several albums' tags in one JSON object instead of
  one), push against the `max_tokens` ceiling faster on large multi-disc
  classical releases, and complicate per-album warning/error reporting.
  Caching removes the main cost of the current one-call-per-album design
  without introducing that fragility.
- Skill-style dynamic instruction loading (as used by Claude Code/Claude.ai
  to load reference material on demand) was also considered and rejected —
  nearly every rule in the system prompt applies to every album this tool
  processes, so there's no meaningful subset to selectively load, and this
  direct API integration has no harness for that loading protocol anyway.

---

## [2.10.0] — PERFORMERSORT instrument leakage fix

### Fixed
- `PERFORMERSORT` was incorrectly including the instrument/voice
  parenthetical carried over from the corresponding `PERFORMER` entry, e.g.
  `PERFORMERSORT: "Barber, Chris (trombone, vocals)"` instead of the
  correct `PERFORMERSORT: "Barber, Chris"`. Sort tags exist purely to
  control alphabetical filing by surname; the instrument is display-only
  decoration on `PERFORMER` and has no bearing on how a name should sort.
  The system prompt now explicitly requires `PERFORMERSORT` to contain the
  reordered name only, with a worked correct/incorrect example, and asks
  the model to specifically double-check this before finalising output —
  it was an easy mistake to make when transforming a whole array of names
  at once and carrying the parenthetical along by habit.

---

## [2.9.0] — Warning text precision fix (disc/file misattribution)

### Fixed
- On multi-disc releases, a `_warnings` entry could incorrectly state which
  disc folder a referenced file actually belongs to — e.g. describing a
  file that physically lives in `Disk 1/` as being in `Disk 2/`. The
  underlying tags were unaffected (track-to-title matching was correct);
  the error was confined to the descriptive warning text itself, most
  likely arising when the model cross-referenced multiple discs' track
  numbers (which repeat across discs, e.g. every disc has its own track
  "02") while composing the warning summary.
- The system prompt now includes an explicit precision requirement: before
  writing any warning that references a specific file, disc, or track, the
  model must re-check the FOLDER AND FILE STRUCTURE listing and quote the
  disc folder name exactly as given there, rather than inferring or
  recalling it from memory. A wrong disc reference in a warning defeats
  the purpose of flagging it in the first place, so this is treated as a
  data-quality error in its own right.

---

## [2.8.0] — Classical ARTIST tag consistency fix

### Fixed
- Album-level `ARTIST` on classical (non-compilation) releases was being
  set inconsistently — sometimes to the composer (e.g. "Johann Sebastian
  Bach"), sometimes mirroring `ALBUMARTIST` (the conductor/ensemble, e.g.
  "The English Concert, Trevor Pinnock"), varying unpredictably between
  releases with otherwise identical performers and composer. Root cause:
  the system prompt defined `ALBUMARTIST` for classical explicitly, but
  never once stated what album-level `ARTIST` should be, leaving Claude to
  improvise a different answer each time. The system prompt now explicitly
  states that `ARTIST` must mirror `ALBUMARTIST` for genuine single-performer
  classical releases, and must never be set to the composer — the composer
  already has its own dedicated `COMPOSER` tag. This closes a gap between
  the code's actual behaviour and the rule already documented (but never
  wired into the prompt) in the standalone Music Tagging Guide.

---

## [2.7.0] — Artist name consistency: prefer canonical Discogs name

### Changed
- Tags now default to the canonical `name` field from a Discogs artist
  credit rather than the `anv` (Artist Name Variation) field. Previously
  `anv` was preferred, on the reasoning that it reflects "how the artist
  was credited on this specific release" — but this caused the same artist
  to be tagged inconsistently across a collection whenever different
  releases credited them slightly differently (e.g. "Mr. Acker Bilk" on
  one CD's Discogs entry vs the canonical "Acker Bilk" used everywhere
  else). `name` matches the artist's main Discogs profile page and is
  the stable identity to tag against, keeping one artist as one entry in
  the Artist browse index across the whole collection.
- A narrow exception remains for cases where `anv` reflects a genuinely
  distinct professional identity (e.g. a deliberate pen name used for a
  specific body of work) rather than an incidental release-specific
  spelling — `name` remains the default in all other cases.

### Added
- `--parent-folder-as-artist` flag for `generate` and `tag`. Uses the name
  of the album folder's parent directory as the album-level `ALBUMARTIST`/
  `ARTIST`, overriding even the canonical Discogs name. Intended for cases
  where the user's own folder structure (e.g. `Acker Bilk/Stranger On The
  Shore/`) already reflects their preferred artist name regardless of how
  Discogs credits that particular release. Only applies to genuine
  single-artist releases — has no effect on `ALBUMARTIST: Various`
  compilations, and does not touch per-track `ARTIST` overrides on
  compilation tracks.
- README updated with a new "Artist name consistency" section explaining
  the `name`/`anv` distinction and when to reach for the new flag.

---

## [2.6.0] — Data-quality warnings and JSON parsing resilience

### Added
- `_warnings` field on `.music-tags.yaml`. When Claude identifies a
  data-quality issue during `generate` — most commonly a mismatch between
  the Discogs tracklist order and the actual ripped audio filenames, but
  also ambiguous credits or other judgement calls — it is now recorded as
  a string in a `_warnings` array rather than left unflagged or expressed
  as free-form reasoning text that broke JSON parsing.
- Warnings are printed to the console immediately after `generate` (and
  again after `apply`, in case a previously-generated file is being applied
  later), and persisted in `.music-tags.yaml` so they remain visible on
  review long after the terminal output has scrolled past.
- The final run summary now includes a warning count (`⚠ N warning(s)
  flagged`) alongside the succeeded/skipped/failed counts, so a warning on
  one album in a large batch run doesn't go unnoticed.
- A warning does not stop an album being tagged — `generate` still writes
  a complete `.music-tags.yaml` using its best judgement (e.g. trusting
  actual audio filenames over a mismatched Discogs position number), with
  the warning flagging that the album deserves a closer look.

### Fixed
- Root cause of a failure mode where Claude, faced with a genuinely
  confusing case (Discogs tracklist order not matching the physical rip),
  responded with prose analysis before the JSON object, causing the whole
  album to fail with a JSON parse error and 0 tags being written. The
  system prompt now explicitly forbids any text outside the JSON object
  under all circumstances, with a concrete worked example matching this
  exact failure mode, and directs this kind of finding into `_warnings`
  instead of prose.
- `generateTagsWithClaude` JSON parsing is now defensive as a second line
  of protection: if the model still includes stray text around the JSON
  object despite the instruction, the outermost `{...}` block is extracted
  and parsed as a fallback, with an automatic warning appended noting that
  recovery was needed, rather than failing the whole album outright.

---

## [2.5.0] — Featuring credits: PERFORMER vs TITLE refinement

### Changed
- Refines the v2.4.0 featuring-artist behaviour. Rather than always moving
  a "feat."/"ft."/"featuring" credit into a `TITLE` suffix, the featured
  artist's contribution is now assessed individually:
  - If their role is reasonably identifiable (e.g. known as a vocalist or
    rapper, or explicitly credited with a role such as "Vocals" in the
    Discogs data), they are added as a `PERFORMER` entry with the role in
    parentheses (e.g. `PERFORMER: "Moor Mother (vocals)"`), and `TITLE` is
    left unchanged with no suffix.
  - If their role cannot be confidently determined (e.g. another producer
    or act whose specific contribution is unclear), the credit falls back
    to the v2.4.0 behaviour: `(feat. Artist Name)` appended to `TITLE`,
    with no `PERFORMER` entry created.
  - Multiple featured artists on one track may be split across both
    mechanisms independently, judged case by case.
- `ARTIST` continues to always hold the primary artist only, regardless of
  which mechanism the featured artist ends up in.
- Featured orchestras/ensembles are unaffected by this refinement and
  continue to always use the `TITLE` suffix approach, since they already
  have dedicated `ORCHESTRA`/`ENSEMBLE` tags separate from `PERFORMER`.
- Genuine duo/collaboration credits (joined with "&", no featuring wording)
  remain unaffected, as in v2.4.0.
- README and the standalone Music Tagging Guide updated with a three-way
  worked example (unclear-role fallback, identifiable-role PERFORMER case,
  and the genuine-duo exception) using tracks from the same release.

---

## [2.4.0] — Featuring-artist handling

### Changed
- Tracks credited as "Artist A feat. Artist B" (or "ft.", "featuring", "with")
  no longer put the combined string into `ARTIST`. The primary artist alone
  now goes in `ARTIST`, with the featured artist(s) appended to `TITLE` in
  parentheses, e.g. `TITLE: "Mouth to Mouth (feat. Rival Consoles)"`,
  `ARTIST: "Douglas Dare"`. Previously the whole "Artist A feat. Artist B"
  string was placed in `ARTIST` unchanged, which cluttered the Artist browse
  index with compound entries that don't match how either artist would
  actually be looked up.
- Genuine duo/collaboration credits (equal billing, joined with "&", no
  "feat."/"ft."/"featuring" wording) are explicitly exempted from this rule
  and continue to be tagged as a single `ARTIST` value, e.g.
  `ARTIST: "Hans-Joachim Roedelius & Tim Story"`.
- The same splitting rule extends to tracks featuring a credited orchestra
  or ensemble (e.g. "Penguin Café feat. The City of Prague Philharmonic
  Orchestra") — `ARTIST` holds the primary act, the featured
  orchestra/ensemble is appended to `TITLE`, and `ORCHESTRA`/`ENSEMBLE` is
  still populated separately as normal.
- README and the standalone Music Tagging Guide updated with examples of
  this convention, including the duo/collaboration exception.

---

## [2.3.0] — Tagging consistency fixes and documentation update

### Fixed
- Sort tags (`COMPOSERSORT`, `CONDUCTORSORT`, `ORCHESTRASORT`, `ENSEMBLESORT`,
  `PERFORMERSORT`, `LYRICISTSORT`) were being applied inconsistently — the
  same style of two-word personal name (e.g. "Ólafur Arnalds") would
  sometimes get a sort tag and sometimes not, across different releases.
  The system prompt now states explicitly that any display name of two or
  more words requires a sort tag, since natural reading order always files
  alphabetically under the first word. Sort tags are only omitted for
  genuine single-word names (mononyms, one-word ensemble names).
- `PERFORMER` formatting was inconsistent when one person was credited on
  multiple instruments on the same track — sometimes combined into one
  entry (`"Name (piano, guitar)"`), sometimes split into a separate entry
  per instrument (`"Name (piano)"`, `"Name (guitar)"`). Standardised on
  combining all instruments for the same performer into a single
  comma-separated parenthetical, avoiding the same person appearing
  repeatedly in the Performer browse index.
- `GENRE` was previously limited to the first/primary value from the
  Discogs `genres[]` array. It is now treated the same way as `STYLE`:
  all genre values are included, output as a YAML array when a release
  has more than one credited genre.
- README and CLI `--help` text were still describing the pre-2.0.0
  `_discogsUrl` stub format and had not been updated for the switch to
  `_discogsReleaseId`. Both now correctly document the Discogs Release ID
  workflow, `DISCOGS_USER_TOKEN`, local cover art priority, `REMIXER`, and
  `--folder-as-album`.

### Changed
- `AlbumTags.GENRE` type widened from `string` to `string | string[]` to
  match `STYLE`, so metaflac tag application (already generic over arrays)
  handles multi-valued genres without further code changes.

---

## [2.2.0] — Genre/style fix and folder-as-album option

### Added
- `--folder-as-album` flag for the `generate` and `tag` commands. When set,
  the album folder name is used as the `ALBUM` tag value instead of the
  Discogs release title. Useful when you have named the folder differently
  from the official release title and want your library to reflect that name.

### Fixed
- `STYLE` values were being truncated to a single entry when the Discogs API
  returned multiple styles. All style values are now preserved and output as
  a YAML array when more than one is present.
- `GENRE` handling clarified: the primary (first) genre from the Discogs
  `genres[]` array is used as a single string value, consistent with how
  music servers expect the field to be populated.

---

## [2.1.0] — Remixer tag and per-track credits

### Added
- `REMIXER` tag support. Discogs credits with role `Remix` or `Remixed By`
  are now mapped to `REMIXER` rather than `ARRANGER`. Supports multiple
  values (array) where more than one remixer is credited on a track.
- Per-track `extraartists` are now explicitly processed for every track.
  Previously, credits nested inside `tracklist[N].extraartists[]` (such as
  remix credits, featured vocalists, and per-track soloists) were being
  silently dropped. The Claude system prompt now explicitly mandates
  inspecting each track's own extraartists array.

### Changed
- Clear distinction between `ARRANGER` (acoustic/orchestral arrangements of
  compositions) and `REMIXER` (electronic reworkings of existing recordings)
  documented in the system prompt and applied consistently.

---

## [2.0.0] — Discogs API and Claude API integration

This release replaces the HTML scraping approach with proper API integrations.
The stub `.music-tags.yaml` format changes from `_discogsUrl` to
`_discogsReleaseId`, which is a breaking change.

### Added
- Discogs API integration via the `disconnect` Node.js client. Release data
  is now fetched as structured JSON from the Discogs v2 database API,
  replacing the previous HTML fetch and parse approach.
- Claude AI API integration via `@anthropic-ai/sdk`. The structured Discogs
  JSON is sent to `claude-sonnet-4-6` with a detailed system prompt encoding
  all tagging conventions. Claude interprets credits, applies naming
  conventions, determines composer/lyricist splits, and generates `GROUP`
  values for classical multi-movement works.
- `DISCOGS_USER_TOKEN` environment variable support. When set, authenticated
  Discogs API requests return full-resolution cover art URLs rather than
  150px thumbnails.
- Two-stage pipeline: the Discogs API handles straightforward field mapping
  (`ALBUM`, `DATE`, `GENRE`, `CATALOGNUMBER` etc.); Claude handles everything
  requiring musical knowledge (credits interpretation, naming conventions,
  classical works grouping, composer/lyricist role determination).
- `REMIXER`, `ENSEMBLE`, `ENSEMBLESORT`, `PERFORMER`, `PERFORMERSORT`,
  `LYRICIST`, `LYRICISTSORT`, `ARRANGER` tags generated from Discogs
  `extraartists[]` role data.
- Per-track `ARTIST` override for compilations, populated from each track's
  credited artist rather than the album-level artist.

### Changed
- Stub `.music-tags.yaml` format: `_discogsUrl` (string) replaced by
  `_discogsReleaseId` (integer). The release ID is the numeric portion of
  the Discogs release URL, e.g. `https://www.discogs.com/release/707363`
  → `_discogsReleaseId: 707363`.
- `axios` dependency removed; replaced by the `disconnect` Discogs client
  and Node.js built-in `https` for cover art download.
- Claude system prompt now receives clean structured JSON rather than raw
  HTML, making responses more reliable and API calls cheaper.

### Removed
- HTML page fetching (`fetchDiscogsPage`) — Discogs was blocking automated
  HTTP requests to release pages. The API is the correct and stable interface.
- `axios` package dependency.

---

## [1.3.0] — Local cover art priority

### Added
- Local cover art support. If a `cover.jpg`, `cover.jpeg`, `cover.png`,
  `cover.gif`, `cover.bmp`, or `cover.webp` file is found in the album
  folder, it is used in preference to downloading cover art from the URL
  in `coverArtUrl`. JPEG variants are checked first. This allows
  higher-resolution or manually sourced artwork to be used without
  modifying the tagging file.

---

## [1.2.0] — Workflow redesign: stub-file driven

This release fundamentally changes how the tool is invoked. Rather than
passing a folder and Discogs URL as command-line arguments, the tool now
walks a directory tree looking for `.music-tags.yaml` stub files.

### Added
- Tree-walking mode. The tool scans a root folder recursively, finding every
  folder that contains a `.music-tags.yaml` file and processing each one.
  Descending stops at album folders — their subfolders (disc folders) are
  not walked for further stubs.
- Stub-driven workflow. A minimal stub containing only `_discogsUrl` triggers
  the generate step. The user creates the stub manually after ripping,
  keeping the Discogs URL as the sole configuration needed per album.
- `isTaggingFileComplete()` check. Albums whose `.music-tags.yaml` already
  contains populated `album` and `discs` sections are skipped on `generate`
  unless `--force` is passed. Allows the tool to be run repeatedly against
  a whole library without redundant API calls.
- Progress reporting across multiple albums: `[N/M]` prefix per album,
  final summary of succeeded/skipped/failed counts.

### Changed
- The `tag` command (formerly `automatic`) now operates on a root folder
  containing multiple album subfolders rather than a single album folder
  with a Discogs URL argument.
- `--discogs` flag removed from CLI — the URL is now read from the stub file.
- `DISCOGSURL` tag in the tagging file now derived from `_discogsUrl` in the
  stub rather than passed as a command-line argument.

---

## [1.1.0] — Command rename and cover art improvements

### Added
- `tag` command (replaces `automatic`). Runs `generate` then `apply` in a
  single pass, leaving the `.music-tags.yaml` on disk for review.
- Cover art is now removed and re-embedded cleanly on each `apply` run.
  Existing `PICTURE` blocks are stripped before import to prevent duplicates
  accumulating on repeated apply runs.
- `--dry-run` flag for `apply` and `tag` commands. Shows which files would
  be tagged and (with `--verbose`) what tag values would be written, without
  modifying any files.
- `--force` flag for `generate` and `tag`. Re-generates tags even if a
  complete `.music-tags.yaml` already exists.
- `--verbose` flag. Prints per-track progress and detailed tag values during
  apply.

### Changed
- `automatic` command renamed to `tag` — more concise and descriptive of
  the actual operation.
- Cover art embedded into every tagged FLAC file individually rather than
  just the first track per disc.

### Fixed
- Temp file for cover art import now uses PID in filename to prevent
  collisions if multiple instances run concurrently.

---

## [1.0.0] — Initial release

### Added
- `generate` command. Fetches a Discogs release page by URL, sends the HTML
  to the Claude API with a tagging system prompt, and writes the resulting
  tag data to a `.music-tags.yaml` file in the specified album folder.
- `apply` command. Reads a `.music-tags.yaml` file and applies all tags to
  FLAC files in the album folder using `metaflac`. Downloads and embeds
  cover art from `coverArtUrl`.
- `automatic` command. Runs `generate` then `apply` in sequence, keeping
  the `.music-tags.yaml` on disk.
- `.music-tags.yaml` format. YAML file containing album-level tags, per-disc
  structure, and per-track tags. Acts as the editable intermediate between
  tag generation and tag application, allowing manual correction before
  writing to files.
- Tag application via `metaflac`. All existing Vorbis comments are cleared
  before new tags are written, making each apply run deterministic.
- Support for single-disc and multi-disc folder layouts. Multi-disc releases
  use subfolders named `<Album> (Disc N)` or `<Album> (Disk N)`.
- Audio file to track number matching by numeric filename prefix
  (e.g. `01 - `, `01.`, `01_`), with positional fallback.
- Tags supported: `ALBUM`, `ALBUMARTIST`, `ARTIST`, `DATE`, `GENRE`,
  `STYLE`, `TRACKNUMBER`, `DISCNUMBER`, `DISCTOTAL`, `DISCSUBTITLE`,
  `CATALOGNUMBER`, `DISCOGSURL`, `SERIES`, `SERIESNUMBER`, `COMPOSER`,
  `COMPOSERSORT`, `CONDUCTOR`, `CONDUCTORSORT`, `ORCHESTRA`,
  `ORCHESTRASORT`, `ENSEMBLE`, `ENSEMBLESORT`, `PERFORMER`,
  `PERFORMERSORT`, `GROUP`, `LYRICIST`, `LYRICISTSORT`, `ARRANGER`.
- Naming conventions: natural reading order display tags with separate sort
  tags (`*SORT`) only where the sort value differs from display; name
  particles handled correctly; titles dropped; pen names and commonly-known
  names used in preference to legal names.
- `ANTHROPIC_API_KEY` environment variable for Claude API authentication.
- `metaflac` prerequisite check on `apply` startup.

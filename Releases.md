# Releases

Version history from MVP 1 through v1.1.0 with shipping dates for This Moment in Strange History.

## MVP 1 — Core Story Engine (March 13, 2026)

The foundation: pick a date, get a story.

- Calendar date picker with amber/stone dark theme
- AI-generated creative nonfiction vignettes (200-300 words)
- Second-person, present-tense immersive storytelling
- "Spin Your Luck" button for alternate stories on the same date
- Event title, year, and MLA 9th edition citation with every story
- Server-side API key protection
- In-memory rate limiting (10 req/IP/60s)
- Input validation (month 1-12, day 1-31, spin 0-50)
- Security headers via vercel.json
- 33 unit tests passing

## MVP 2 — Voice Narration (March 14, 2026)

Added "Read to Me" — hear the story narrated aloud.

- ElevenLabs TTS integration with Adam voice (deep, authoritative narrator)
- "Read to Me" button with loading/playing/stopped states
- Auto-play after audio loads
- "Stop Reading" button to halt narration
- Audio auto-stops when picking a new date or spinning
- Download button — save narration as MP3
- Narration ending reads: event title, date, year, then branding outro
- Branding: "This audio is created by This Moment in Strange History. Copyright 2026."
- Download filename includes event title (e.g., `this-moment-in-strange-history-the-fall-of-the-berlin-wall.mp3`)
- 54 tests passing

## MVP 3 — Background Music (March 14, 2026)

Added subtle ambient music that plays during narration.

- Dreamscape piano loop generated via ElevenLabs Sound Effects API
- Saved as static asset (`public/audio/ambient-bg.mp3`) — zero per-request cost
- Plays at 10% volume — subtle, non-intrusive
- Music starts when narrator begins, stops when narrator stops
- Mute toggle button (music note icon with strikethrough when muted)
- Mute only affects volume — does not start or stop playback independently
- 61 tests passing

## MVP 4 — Strange Encounter (March 14, 2026)

Added genre-based discovery — explore history through thematic lenses.

- "Strange Encounter" button replaces "Spin Your Luck" — same date, random genre
- 20 curated strange history genres: Unexplained Disappearances, Mass Hysteria & Panic, Cursed Objects & Places, Bizarre Deaths, Cryptids & Creature Sightings, Paranormal Investigations, Medical Oddities, Strange Weather & Natural Anomalies, Eerie Coincidences, Forgotten Experiments, Bizarre Laws & Trials, Haunted History, Strange Crimes, Mysterious Signals & Messages, Doomsday Predictions & Cults, Time Slips & Glitches, Odd Traditions & Rituals, Weird Science, Lost Civilizations & Ruins, Unsolved Mysteries
- Genre used as thematic lens for AI story generation via Kajiro IQ Pro prompting
- Genre badge displayed on story card
- Genre validation on server-side
- 70 tests passing

## MVP 5 — Auto-TTS Pipeline (March 14, 2026)

Seamless audio experience — narration auto-generates as part of the story pipeline.

- Auto-generate TTS audio immediately after story loads (no manual button click)
- Multi-phase loading states: "Uncovering history..." then "Finding our history professor..."
- Play/Pause toggle replaces the old "Read to Me" / "Stop Reading" buttons
- Replay button to restart narration from the beginning
- Background music fade-in (0 to 15% volume over 2 seconds)
- Background music pauses/resumes in sync with narrator play/pause
- Full audio state reset on date change and Random History click
- Reduced Claude API max_tokens from 2048 to 1024 for faster response times
- fetchStory() returns data directly for zero-delay TTS trigger
- Removed manual "Read to Me" button — audio is now fully automatic
- 74 tests passing

## MVP 6 — Autoplay Fix + Pipeline Timing (March 14, 2026)

Fixed browser autoplay policy and added real-time performance feedback.

- `warmUp()` pattern — creates Audio element synchronously during user click to satisfy browser autoplay policy, then reuses it for TTS playback after async API calls complete
- Real-time elapsed timer during both loading phases (updates every 100ms)
- Pipeline timing breakdown on story card: "Story Xs · Audio Ys · Total Zs"
- `phaseStartRef` uses `useRef` (not state) for synchronous timing accuracy in async code
- Timing resets on every new date selection or Random History click
- 78 tests passing

## MVP 7 — Efficiency Review (March 14, 2026)

Code quality pass — removed dead code, fixed bugs, optimized performance.

- Fixed `handleEnded` identity bug — converted to `useRef` for stable `addEventListener`/`removeEventListener` identity
- Removed dead `audioPaused` prop from StoryCard (accepted but never used in rendering)
- Added defensive `URL.revokeObjectURL` guard in `speak()` to prevent blob memory leaks
- Removed redundant `cleanup()` call inside `warmUp()` (callers already call cleanup)
- Extracted `runPipeline()` to unify `handleDateSelect` and `handleRandomHistory` flows
- Moved `formatMs` to module scope (was recreated every render)
- Switched ElevenLabs model from `eleven_multilingual_v2` to `eleven_turbo_v2_5`
- Set ElevenLabs `style: 0` to reduce TTS latency
- Reduced Claude `max_tokens` from 1024 to 512
- 78 tests passing (8 files changed, 62 insertions, 90 deletions)

## MVP 8 — Streaming Pipeline + Speed Optimization (March 14, 2026)

3x faster pipeline — unified streaming endpoint with faster AI models.

- **Unified `/api/pipeline` endpoint** — single NDJSON streaming request handles both story generation and TTS audio, eliminating client round-trip between phases
- **Server-side overlap** — TTS generation fires immediately after story completes on the server, without waiting for story data to reach the client first
- **Claude Haiku model** (`claude-haiku-4-5-20251001`) — ~3-5x faster story generation vs Sonnet
- **ElevenLabs Flash model** (`eleven_flash_v2_5`) — fastest available TTS model, lowest latency
- **Shorter vignettes** (150-200 words vs 200-300) — less text = faster TTS generation
- **NDJSON streaming** — client reads story and audio as separate lines; story displays immediately while TTS still generates
- **Shared prompt module** (`src/lib/prompts.ts`) — system prompt and tool definition extracted to shared module, eliminating duplication between `/api/history` and `/api/pipeline`
- **`playBlob()` method** on `useTextToSpeech` — plays pre-fetched audio blobs directly, bypassing the standalone `/api/tts` fetch
- **`setLoadingState()` method** on `useTextToSpeech` — allows pipeline orchestrator to control TTS loading indicator during server-side audio generation
- **Pipeline helpers** on `useHistoryStory` — `startLoading()`, `setResult()`, `setErrorState()` enable streaming pipeline to update story state without calling `fetchStory()`
- Standalone `/api/history` and `/api/tts` endpoints kept as fallbacks
- Previous pipeline: Story ~13s (Sonnet) + Audio ~18.5s (Turbo) = ~31.4s sequential
- Target pipeline: Story ~3-4s (Haiku) + Audio ~5-8s (Flash) = ~8-12s with server overlap
- 94 tests passing

## MVP 9 — Voyagers! Music + Autoplay Fix (March 15, 2026)

Replaced ambient music with Voyagers!-themed soundtrack and fixed audio reliability.

- Replaced dreamscape piano with **Chronostream Runner** — a Voyagers!-themed ambient track
- Fixed browser autoplay silence with `warmUp()` pattern for background music (mirrors TTS warmUp)
- Professional **fade-in (2s) / fade-out (3s)** with asymmetric durations — mirrors broadcast audio practice
- Reduced volume to 12% for the fuller orchestral track
- Background music fades out gracefully after narration copyright outro finishes
- Themed loading messages: archive/scroll phase ("Searching the archives...") and Voyagers! phase ("The Omni is locked on...")
- Per-request cost estimation displayed on story card (Claude input/output tokens + ElevenLabs characters)
- 209 tests passing

## MVP 10 — System-Controlled Collapsible Accordion (March 15, 2026)

Cards persist in DOM — system choreographs expand/collapse for a polished UX.

- Reusable `<Collapsible>` component with `locked` mode — system-controlled expand/collapse, no user toggle
- LoadingState and StoryCard **persist in DOM permanently** — no more conditional unmount/remount
- LoadingState auto-expands during pipeline processing, auto-collapses when narration starts
- StoryCard auto-expands when narration begins playing
- Non-interactive headers with animated chevron indicator (rotates on state change)
- Smooth `maxHeight` + opacity transitions via measured `scrollHeight`
- Cards stay visible as collapsed headers even when not active
- 214 tests passing

## v1.0.0 — Branding & Metadata (March 15, 2026)

Professional branding, PWA support, and social sharing metadata.

- **Midjourney cinematic logo** — `logo-full.png` replaces text header in `page.tsx` via `next/image` with `priority` (LCP preload)
- **Hybrid favicon system** — Multi-size ICO (16/32/48px), Apple touch icon (180px), Android Chrome icons (192/512px) generated from Midjourney app icon
- **PWA manifest** — `site.webmanifest` with standalone display, stone-950 background, amber theme color
- **Open Graph + Twitter Cards** — Full social preview metadata in `layout.tsx` with `metadataBase` for production URL resolution
- **SVG timeline motif** — Flat `logo.svg` for inline/themeable use cases
- **Dev scripts** — `start.sh` / `stop.sh` convenience scripts for dev server
- **Bug fixes** — metadataBase warning resolved (see [#23](https://github.com/SeasonalHawk/this-moment-in-history/issues/23)-[#29](https://github.com/SeasonalHawk/this-moment-in-history/issues/29)), branding implementation (see [#31](https://github.com/SeasonalHawk/this-moment-in-history/issues/31))
- 214 tests passing

## v1.1.0 — Calendar Lock, Close Button & Browser Cleanup (March 15, 2026)

UX polish — calendar lock, full app reset, and browser cleanup.

- **Calendar close-gated lock** — calendar disables when a story loads, only re-enables when the user clicks X (close button). No other button or playback state controls the lock.
- **X close button** on StoryCard — aborts pipeline, stops audio/music, clears all state, deselects date, returns app to initial "pick a date" state
- **"Strange Encounter" rebrand** — renamed from "Random History". Uses same date with a random genre (genre IS the randomness)
- **Genre on every story** — both initial date pick and Strange Encounter always assign a random genre badge
- **Browser tab close cleanup** — `pagehide` + `visibilitychange` events abort pipelines and stop all audio when the tab closes or hides
- **Stable cleanup refs** — `useRef` pattern prevents event listeners from re-registering on every render
- **Portable procedure doc** — `docs/procedure-calendar-lock-and-reset.md` for porting the calendar lock + reset pattern to other projects
- **API key validation tests** — new `apiKeyValidation.test.ts` covering all 3 endpoints
- 234 tests passing (14 test files)

## Build Timeline

| Metric | Build Guide Estimate | Actual |
|--------|---------------------|--------|
| Total timeline | 3 days (8-11 hrs) | 3 evening sessions |
| MVP 1 complete | Day 1-2 | March 13, 2026 (3.5 hrs) |
| MVP 2 + MVP 3 complete | — | March 14, 2026 (1.5 hrs) |
| MVP 4 + MVP 5 + MVP 6 complete | — | March 14, 2026 (same session) |
| MVP 7 + MVP 8 complete | — | March 14, 2026 (same session) |
| MVP 9 + MVP 10 complete | — | March 15, 2026 |
| v1.0.0 (branding + metadata) | — | March 15, 2026 |
| v1.1.0 (calendar lock + close + cleanup) | — | March 15, 2026 |
| Total time | 8-11 hrs | ~8 hrs |
| Built with | — | Claude Code + Kajiro IQ Pro |

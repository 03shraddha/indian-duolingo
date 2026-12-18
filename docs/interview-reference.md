# Interview reference

Back to the [README](../README.md).

### Overview

Indian Duolingo teaches everyday spoken phrases across six Indian languages, no grammar rules, no account needed, 2 to 5 minutes per lesson.

**What it does:**
- User picks a language → works through 5 to 6 exercises → earns XP and builds a streak
- Three exercise types: Listen & Identify, Speak & Repeat, Select the Phrase
- Backend calls Sarvam AI on demand for audio generation and pronunciation scoring
- All progress lives in the browser's `localStorage`, no database, no backend state

**AI models powering it:**

| Model | Role | Where it's used |
|-------|------|----------------|
| `bulbul:v3` | Text-to-speech | Generates audio for every phrase in every language |
| `saarika:v2.5` | Speech-to-text | Transcribes the user's mic recording in Speak & Repeat |

Pronunciation is then scored by comparing the STT transcript to the expected phrase using **bigram similarity**, a lightweight string-matching heuristic that doesn't require a separate ML model.

---

### Narrative

**How it started: Hindi only**
- Began as **BhaashaPath**, a Hindi vocabulary app
- First pivot: stop teaching word lists and grammar; teach phrases people actually say (ordering chai, asking directions, agreeing/disagreeing)
- That reframe came before any exercise was built and shaped every content decision after

**Expanding to six languages**
- Adding a second language immediately revealed a structural problem: any language-specific value hardcoded in exercise logic became a bug
- Forced a clean split, language config (speaker names, font classes, lesson file paths) is separate from exercise rendering logic
- Adding a language now requires touching **six separate locations**: TypeScript union type, language config map, lesson data file, lessons index, Google Font import, CSS script class, all six must be updated together or the language appears in the selector but breaks mid-exercise

**Why type-translation was removed**
- Early design had users type the Hindi equivalent of an English phrase
- Problem: typing in a non-Latin script on a mobile keyboard requires already knowing that script, it excluded every beginner
- Replaced with **Select the Phrase (MCQ)**: four options shown in native script with Roman transliteration directly below each one, readable without any prior script knowledge

**Solving TTS latency**
- Original flow: call Sarvam API → wait for full base64 WAV to download → play
- When perceived load time was too long, switched to **`MediaSource` streaming**:
  - Backend streams audio in chunks over HTTP
  - First chunk plays immediately while the rest buffers in the background
  - Cuts perceived wait time from "wait for the whole file" to "starts almost instantly"

**The iOS audio bug**
- WebKit (Safari/iOS) requires a user gesture before any audio context can be created, Chrome does not
- The streaming approach initialized the audio context before any gesture had occurred, causing a silent failure that only showed up on iOS
- Fix: detect platform at startup, defer audio context creation to the first explicit tap
- Required making every exercise component gesture-aware

**TTS model upgrade: v2 → v3**
- `bulbul:v2` speaker names (e.g., `anushka`, `abhilash`) are invalid on `v3`
- `v3` doesn't return a descriptive error, it just fails silently at runtime
- Only discovered in production; fixed by pinning an explicit valid speaker list per language in config

**Testing came last**
- Vitest tests were added one commit before the Render deployment was configured
- The tests cover XP accounting and progress state, the exact two areas where bugs appeared just before launch
- Classic build-first, harden-before-deploy trajectory under time pressure

---

### Technical Reflection

**Constraints**

| Constraint | What it means in practice |
|-----------|--------------------------|
| `bulbul:v3` speaker names are a fixed closed list | Using any v2 speaker name fails silently at runtime, not caught until production |
| iOS WebKit audio context rules differ from Chrome | Entire class of bugs that don't reproduce during development |
| `MediaSource` unsupported in older Safari | Two audio delivery paths (streaming + full WAV fallback) must both be maintained |
| Default single uvicorn worker | TTS requests queue under concurrent load, latency scales linearly with users |
| `localStorage`-only persistence | No multi-device sync; clearing browser data wipes all progress with no recovery |

**How key problems were resolved**

| Problem | Solution |
|---------|---------|
| High TTS perceived latency | Stream via `MediaSource`, first chunk plays immediately |
| iOS audio context crash | Gate initialization behind user gesture; detect platform at app start |
| Streaming path failure risk | Keep `/tts` (full WAV) endpoint as fallback alongside the streaming path |
| Pronunciation scoring without an ML model | Bigram similarity between STT output and expected text; pass/fail thresholds at 0.85 / 0.65 / 0.50 |
| v2 speaker names breaking v3 TTS | Hardcode the valid v3 speaker list per language in config; never derive from user input |

**What breaks at scale**
- **Concurrency**: One uvicorn worker handles all TTS calls sequentially, 10 concurrent users means the 10th user waits for all 9 ahead of them
- **Storage**: `localStorage` has per-domain size limits; users studying multiple languages simultaneously will accumulate state faster
- **Pronunciation scoring**: Bigram similarity handles short phrases well but produces inconsistent results on longer sentences where multiple valid word orders exist
- **Language additions**: The six-file update requirement has no enforcement mechanism, a partial add leaves the language visibly broken in the UI

**Maintenance risks**
- Sarvam may rename or deprecate speakers in `bulbul:v3`; the speaker mapping lives in app code, so any change requires a redeploy
- As Hindi expands past 9 lessons, the flat one-file-per-language structure will need an index layer or splitting by unit
- The dual audio path (streaming + WAV fallback) doubles the surface area for future audio bugs

# Speranzan — Architecture Plan

> A web app that plays YouTube playlist audio through spatial/environmental audio
> filters, themed around the diegetic soundscapes of Arc Raiders' main menu locations.

---

## 1. Product Summary

The user opens the app, pastes a YouTube playlist URL, and presses play. The audio
is routed through a Web Audio API filter chain that makes it sound like it's
emanating from a specific physical location inside Arc Raiders' underground megacity,
Speranza. The active location is detected automatically by watching the game window
via screen-share, or selected manually.

---

## 2. Core Technical Problems (in order of difficulty)

### 2a. YouTube Audio Routing (Hard — Cross-Origin Constraint)

YouTube's iframe API loads audio in a sandboxed cross-origin iframe. You cannot
attach `createMediaElementSource` to it directly. Three viable options:

| Option | Mechanism | Legality | Complexity |
|---|---|---|---|
| **A. Backend stream resolver** | Node.js backend uses `yt-dlp` to resolve the audio stream URL (not download — just the CDN URL). Frontend creates a `<audio>` element with that URL, routes through Web Audio API. | Gray area (YouTube ToS §4.1) but purely streaming, no storage | Medium |
| **B. Tab audio capture** | `getDisplayMedia({ audio: true })` or `getDisplayMedia({ preferCurrentTab: true })` to capture the current browser tab's audio output. Process that MediaStream through Web Audio API. | Clean | Medium — requires user permission UX |
| **C. Browser extension** | `chrome.tabCapture` API — captures tab audio without cross-origin limits | Clean | High — requires extension install |

**Recommended: Option A** (backend resolver) for lowest friction. The user opens the
app, pastes the playlist, and it just works. If YouTube ToS is a concern, fallback to
Option B.

### 2b. Audio Filter Chain (Medium)

Web Audio API natively supports everything needed:
- `ConvolverNode` — reverb/room simulation using Impulse Responses (IR files)
- `BiquadFilterNode` — EQ, low-pass, high-pass, band-pass
- `DynamicsCompressorNode` — compression
- `WaveShaperNode` — distortion/saturation (for speaker/radio crunch)
- `GainNode` — volume staging
- `StereoPannerNode` / `PannerNode` — spatial positioning
- `DelayNode` — early reflections

Each location gets a **preset** — a serializable JSON object describing the
parameters for each node in the chain. The chain is fixed; only parameters change.

### 2c. Game State Detection (Hard — Requires Screen Access)

To automatically know which Arc Raiders tab is active, the app needs to see the game.
Two approaches:

| Option | Mechanism | Accuracy | Friction |
|---|---|---|---|
| **A. Screen capture + frame analysis** | `getDisplayMedia()` on the game window. Periodically draw frames to an offscreen `<canvas>`. Analyze pixel colors in known UI regions (tab bar) or run Tesseract.js OCR on the tab text. | High if calibrated | User must share game window |
| **B. Manual toggle** | UI buttons for each location. User manually switches. | Absolute | None |
| **C. Companion script (stretch)** | Tiny Python/Node script reads active window title or process memory for game state, sends to app via WebSocket | High | Requires script install |

**Recommended: Start with Manual toggle (B), ship screen-capture detection (A) as a
second pass.** The manual UI is necessary anyway as a fallback.

For screen-capture detection, we don't need full OCR. Arc Raiders' UI tabs are likely
consistent colors and positions. We can:
1. Let the user do a one-time calibration (click each tab while the detector is
   recording to capture reference color samples per region).
2. At runtime, sample a small pixel cluster in each tab's region and compare.
This is fast, lightweight, and doesn't require Tesseract.

---

## 3. Location Audio Profiles

Each location in Speranza has a distinct feel. These will be the initial preset
hypotheses — they'll need tuning once we have real in-game audio references.

| Location | Space Type | Filter Character |
|---|---|---|
| **Play** | Large staging/deployment hall | Long reverb tail, slight low-mid buildup, industrial sub-rumble bed |
| **Workshop** | Metal fabrication bay | Short metallic reverb, mid-heavy EQ, mechanical room clatter |
| **Raider** | Personal locker/character alcove | Small room, warm and dry, intimate — least filtered |
| **Traiders — Celeste** | Clean vendor stall | Neutral EQ, light room verb, professional PA quality |
| **Traiders — SHANI** | Underground market | Gritty, slight saturation, close-mic warmth |
| **Traiders — TIAN WEN** | Technical/medical bay | Clinical, slightly bright, tight controlled reverb |
| **Traiders — LANCE** | Outdoor or rugged booth | Wider stereo, slight wind-roll LPF on highs, open reverb |
| **Traiders — APOLLO** | Energetic open space | Punchy, tight compression, slight brightness |
| **DECKS / STORE** | Operations command center | PA system curve (bandpass 200Hz–8kHz), slight distortion, mono broadcast |

Each preset is a single JS/TS object exported from `src/audio/presets/`. Nothing
special to add a new one — just add a file.

---

## 4. Tech Stack

```
Frontend             React 18 + TypeScript + Vite + Tailwind CSS
Audio                Web Audio API (native browser, zero deps)
Impulse Responses    Free IR files from OpenAIR / EchoThief (bundled in /public/ir/)
Backend              Node.js + Express (minimal — only for stream URL resolution)
YouTube              yt-dlp (subprocess) or ytdl-core (npm) — stream URL only
Real-time detection  getDisplayMedia + requestAnimationFrame canvas sampling
State management     Zustand (lightweight, no boilerplate)
Build / Monorepo     pnpm workspaces
```

No database. No auth. No accounts. Stateless.

---

## 5. Project Structure

```
speranzan/
├── packages/
│   ├── frontend/
│   │   ├── public/
│   │   │   └── ir/                      ← Impulse Response .wav files per location
│   │   │       ├── play.wav
│   │   │       ├── workshop.wav
│   │   │       └── ...
│   │   ├── src/
│   │   │   ├── audio/
│   │   │   │   ├── AudioEngine.ts       ← Web Audio context, node graph lifecycle
│   │   │   │   ├── FilterChain.ts       ← Builds/tears down the node chain
│   │   │   │   ├── presets/
│   │   │   │   │   ├── types.ts         ← LocationPreset interface
│   │   │   │   │   ├── play.ts
│   │   │   │   │   ├── workshop.ts
│   │   │   │   │   ├── raider.ts
│   │   │   │   │   ├── traiders/
│   │   │   │   │   │   ├── celeste.ts
│   │   │   │   │   │   ├── shani.ts
│   │   │   │   │   │   ├── tianwen.ts
│   │   │   │   │   │   ├── lance.ts
│   │   │   │   │   │   └── apollo.ts
│   │   │   │   │   └── decks-store.ts
│   │   │   │   └── index.ts             ← Re-exports all presets as a map
│   │   │   ├── detection/
│   │   │   │   ├── GameDetector.ts      ← Manages screen capture stream
│   │   │   │   ├── FrameAnalyzer.ts     ← Canvas pixel sampling + calibration
│   │   │   │   └── calibration.ts       ← Stores/loads calibration data (localStorage)
│   │   │   ├── playlist/
│   │   │   │   ├── PlaylistManager.ts   ← Queue, shuffle, skip logic
│   │   │   │   └── api.ts               ← Calls backend /api/* endpoints
│   │   │   ├── store/
│   │   │   │   └── index.ts             ← Zustand store (app state)
│   │   │   ├── components/
│   │   │   │   ├── Player/              ← Play/pause/skip/scrub
│   │   │   │   ├── PlaylistInput/       ← URL input + playlist track list
│   │   │   │   ├── LocationPanel/       ← Manual location selector + calibration UI
│   │   │   │   ├── FilterControls/      ← Per-parameter sliders for active preset
│   │   │   │   └── DetectionStatus/     ← Screen capture status indicator
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── index.html
│   │   ├── vite.config.ts
│   │   └── package.json
│   └── backend/
│       ├── src/
│       │   ├── routes/
│       │   │   ├── playlist.ts          ← GET /api/playlist?url= → track list
│       │   │   └── stream.ts            ← GET /api/stream?videoId= → audio URL
│       │   ├── lib/
│       │   │   └── ytdl.ts              ← yt-dlp wrapper
│       │   └── server.ts
│       └── package.json
├── pnpm-workspace.yaml
└── package.json
```

---

## 6. Audio Engine Design

The filter chain is a **fixed graph** that is always live once audio is playing.
Preset switching only updates parameters — no graph rebuilding, no clicks/pops.

```
AudioSourceNode  (from <audio> element via createMediaElementSource)
       │
   GainNode       (input gain)
       │
   BiquadFilter   (high-pass — removes sub-bass rumble or roll-off)
       │
   BiquadFilter   (low-pass or shelf — presence / air control)
       │
   BiquadFilter   (mid peak/cut — for character of each space)
       │
   WaveShaperNode (saturation — 0 = clean, 1 = radio crunch)
       │
   ConvolverNode  (room IR — main spatial character)  ← bypassed when dry=1
       │
   DynamicsCompressor (glues it together post-reverb)
       │
   StereoPannerNode   (subtle width for each location)
       │
   GainNode       (output / makeup gain)
       │
  AudioContext.destination
```

The `ConvolverNode` uses a `.wav` Impulse Response loaded per location. IR files are
small (50–200 KB each) and preloaded on app start.

Parameter transitions use `audioParam.linearRampToValueAtTime()` with a ~300ms ramp
to avoid clicks when switching locations.

---

## 7. Game Detection Flow

```
User clicks "Enable Game Detection"
    → getDisplayMedia({ video: true }) — user picks the Arc Raiders window
    → MediaStream stored in GameDetector
    → Video element (hidden) renders stream
    → Every 500ms: draw current frame to offscreen canvas (320×180 scaled)
    → FrameAnalyzer samples pixel at calibrated coordinates for each tab region
    → Compare sample to calibration reference colors (Euclidean distance in RGB)
    → If distance < threshold → emit locationChange event
    → AudioEngine transitions to new preset
```

Calibration is a one-time guided process:
1. "Click each tab in Arc Raiders, then click the matching button here."
2. We capture the frame and record the pixel cluster for that region.
3. Saved to localStorage. Never needs to be done again.

---

## 8. Open Questions Before Coding

These need answers before we finalize the build:

1. **YouTube integration legal comfort level** — Option A (backend yt-dlp) or Option B
   (tab audio capture)? Option A is simpler UX. Option B is ToS-clean.

2. **Impulse Response files** — Do you have references for what each space sounds like
   in game? We can use generic IR files (large hall, small metal room, etc.) to start,
   but tuning will require listening to actual in-game audio or finding community clips
   of each menu tab's ambient sound.

3. **Game detection priority** — Should auto-detection be in v1, or is manual location
   selection good enough to ship?

4. **Packaging target** — Pure web app (requires running the Node backend locally), or
   would you want an Electron wrapper eventually so it's a single installable .exe?

5. **Traiders sub-tab detection** — The Traiders tab has 5 sub-merchants. Can the
   screen capture reliably detect which sub-tab is active, or do we treat "Traiders" as
   a single profile?

---

## 9. Build Phases

### Phase 1 — Core Audio (no YouTube, no detection)
- Monorepo scaffold, Vite + React frontend
- Web Audio Engine + Filter Chain
- All location presets (with placeholder parameters)
- Manual location selector UI
- Test with a local audio file

### Phase 2 — YouTube Integration
- Backend with yt-dlp stream resolver
- Playlist loader (parse YouTube playlist → ordered track list)
- Player controls (play/pause/skip/shuffle)
- Connect audio stream to Web Audio chain

### Phase 3 — UI Polish
- Now playing display, album art
- FilterControls panel (sliders for every parameter in active preset)
- Visual feedback (waveform or frequency analyzer via AnalyserNode)
- Responsive layout

### Phase 4 — Game Detection
- Screen capture setup + hidden video element
- Calibration wizard UI
- FrameAnalyzer + location inference
- Detection status indicator (active/inactive/confidence)

### Phase 5 — Tuning
- Replace placeholder IR files with tuned ones
- Dial in preset parameters with real in-game audio reference
- Performance profiling (Web Audio graph overhead)

# LRC Flow

**An OLED-first, zero-dependency A2 Enhanced LRC lyrics player featuring word- and syllable-level karaoke synchronization across a dual Voice Dust & Flow stage.**

![Zero Dependencies](https://img.shields.io/badge/dependencies-none-000000?style=flat-square)
![A2 Enhanced LRC](https://img.shields.io/badge/format-A2%20Enhanced%20LRC-141417?style=flat-square)
![Pure OLED](https://img.shields.io/badge/canvas-True%20OLED%20%23000000-000000?style=flat-square)
![Web Audio API](https://img.shields.io/badge/audio-Web%20Audio%20API-141417?style=flat-square)

---

## Overview

**LRC Flow** is built for listeners, lyricists, and karaoke timers who want a focused, typography-driven lyrics experience rather than a bloated media manager. Drop an audio file and an **A2 Enhanced `.lrc`** file—or paste raw A2 timestamps with no audio at all using the built-in **Virtual Clock**—and watch every syllable sweep cleanly in real time at 60–120 fps.

### Key Capabilities

- **Anti-Disjointed Syllable Rendering** — Syllables within a word stay grouped inside an indivisible `.lrc-word` wrapper (`white-space: nowrap`) with zero spacing between `.lrc-syl` spans, preserving natural kerning and preventing mid-word line breaks.
- **2-Stage Karaoke Highlighting** — Inactive lines remain muted; when a line activates, it elevates cleanly and each syllable fills smoothly left-to-right via `requestAnimationFrame` CSS gradient progress (`--p`) while completed syllables remain illuminated.
- **Built-In Web Audio Synth Demos** — Ships with three playable A2-synced electric piano / synth demos (`Remind Me`, `Midnight Frequency`, and `Starlight Silhouette`) for immediate out-of-the-box testing.
- **LRC-Only Virtual Clock** — Test, edit, and preview `.lrc` syllable timing without attaching any audio file.

---

## Dual-Stage Architecture

Switch stages at any time from the header bar or by pressing **`M`**:

```mermaid
flowchart LR
  Input["Audio / Web Audio Synth / Virtual Clock + A2 .lrc"] --> Parser["parseA2LRC() & Word Grouping"]
  Parser --> Loop["60fps+ requestAnimationFrame Master Loop"]
  Loop -->|"Stage: Voice Dust (M)"| Dust["AudioEngine AnalyserNode + VoiceDustEngine Canvas (Glyph / Dot / Tile)"]
  Loop -->|"Stage: Flow (M)"| Flow["Pure #000000 OLED Multi-Line Karaoke (Zero Canvas / Zero Analyser)"]
```

### 1. Voice Dust Stage (`M`)

Inspired by [`voice-dust`](https://github.com/linziyan0410-crypto/voice-dust), the Voice Dust card pairs live syllable timing with audio-reactive particle physics:

- **Three Matrix Variants** (`1`, `2`, `3`):
  - **As Glyph** — ASCII density ramp (`.,:;+*esvozck238#@MW`) with a controlled ~14 Hz shimmer cadence.
  - **Dot** — Circular dot matrix with radial highlight halos on high-energy peaks.
  - **Tile** — Soft-edged rounded square matrix.
- **Two Lyric Reveal Modes**:
  - **Dust Reveal** — Syllables materialize progressively from blur as dust particles arrive.
  - **Line Guide** — Full active line stays dimly visible while each syllable sweeps bright left-to-right.
- **Five + One Color Presets**:
  - **White** (`#FFFFFF`), **Aqua** (`#72E8DC`), **Lilac** (`#E7D2F8`), **Graphite** (light `#EAEAEA` card surface with dark `#1F1F1F` ink on an `#000000` outer OLED stage), **Mist & Sand** (duotone `#E3D6C5` / `#B6C1CE`), plus a **Custom** color picker.
- **Physics Pipeline**:
  - Frame-rate-independent `dt` exponential smoothing (fast attack, smooth release).
  - Gaussian spatial smoothing across a center-peaked bottom matrix with continuous float cell-energy transitions.
  - Cubic-Bézier dust particles with `easeOutCubic` flight converging directly onto the bounding box of the currently active syllable.

### 2. Flow Stage (`M`)

A distraction-free, true **`#000000` OLED** multi-line karaoke stage. By design, **Flow Mode runs zero canvas rendering and zero `AnalyserNode` sampling**:

- **Synced** — Auto-scrolling karaoke stage with top/bottom OLED edge fade masks and optional **Depth Blur** on inactive lines. Click any line to seek; scrolling manually pauses auto-scroll and reveals a **Sync to Active** pill.
- **Static** — Clean full-text lyrics reading view.
- **A2 Raw** — Live-editable A2 `.lrc` source editor with instant **Apply & Sync** and **Download `.lrc`**.

---

## Quick Start

LRC Flow is a single self-contained web application with **no build step and no package dependencies**.

### Option 1: Open Directly
1. Clone or download this repository.
2. Open [`index.html`](index.html) directly in any modern Chromium, Firefox, or Safari browser.

### Option 2: Serve Locally
```bash
git clone https://github.com/erased-lrc/lrc-flow-lyrics-player.git
cd lrc-flow-lyrics-player
python3 -m http.server 8080
```
Then visit `http://localhost:8080` in your browser.

> Sample A2 Enhanced `.lrc` files are included in [`examples/`](examples/) so you can drag-and-drop them onto the player right away.

---

## Controls & Keyboard Shortcuts

| Input | Action |
| --- | --- |
| `Space` | Play / Pause |
| `←` / `→` | Seek backward / forward 3 seconds |
| `M` | Toggle between **Voice Dust** and **Flow** stages |
| `1` / `2` / `3` | Switch Voice Dust variant (`As Glyph`, `Dot`, `Tile`) |
| `F` | Toggle Zen Fullscreen mode |
| `Esc` | Exit Zen mode or close open drawers |
| Drag & Drop | Drop audio (`.mp3`, `.wav`, etc.) and/or `.lrc` / `.txt` files anywhere on the page |

### Additional Tools
- **Playback Speed**: Cycle between `0.5x`, `0.75x`, `1x`, and `1.25x` in the Voice Dust transport bar.
- **Sync Offset Tuner**: Fine-tune lyrics timing from `-1000ms` to `+1000ms` in `50ms` increments.
- **Typography & Feel (`Style`)**: Choose from curated fonts (`JetBrains Mono`, `Inter`, `Plus Jakarta Sans`, `Nunito`, `Architects Daughter`) or upload custom `.ttf`, `.otf`, `.woff`, or `.woff2` fonts; adjust Flow lyric size (`20px–44px`), transition feel (`Silky`, `Snappy`, `Gentle`), and Flow Inactive Depth Blur.

---

## A2 Enhanced LRC Format

LRC Flow parses standard `[mm:ss.xx]` line timestamps, inline `<mm:ss.xx>` syllable timestamps, multi-timestamp lines, and header metadata (`[ti:]`, `[ar:]`, `[offset:]`). If a file has only line-level timestamps, LRC Flow automatically falls back to proportional word-level interpolation.

See [`docs/a2-lrc-format.md`](docs/a2-lrc-format.md) for syntax details and formatting best practices.

---

## Repository Structure

```text
lrc-flow-lyrics-player/
├── index.html                  # Complete single-file application (UI, A2 parser, Web Audio engine, Voice Dust renderer)
├── README.md                   # Project documentation
├── .editorconfig               # Consistent editor formatting rules
├── .gitignore                  # OS, editor, and local tooling ignores
├── .nojekyll                   # Bypass Jekyll processing for static hosting / GitHub Pages
├── docs/
│   └── a2-lrc-format.md        # A2 Enhanced LRC syntax & anti-disjointed rendering reference
└── examples/
    ├── remind-me.lrc           # Sample A2 LRC (Remind Me)
    ├── midnight-frequency.lrc  # Sample A2 LRC (Midnight Frequency)
    └── starlight-silhouette.lrc# Sample A2 LRC (Starlight Silhouette)
```

---

## Acknowledgements

- **Voice Dust** visual style and particle-matrix inspiration: [`linziyan0410-crypto/voice-dust`](https://github.com/linziyan0410-crypto/voice-dust) (MIT License).

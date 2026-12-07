https://kivibubi.github.io/CSND-Audio-Effect-Tool/

# Sound Effects Studio

A single-file, browser-based audio effects workstation. Load an audio file or record from your microphone, shape the sound with real-time effects, and export the result in the format of your choice — all processing happens locally in your browser, with no server and no uploads.

## Features

### Audio Loading
- Drag & drop or click to load an audio file
- Supported formats: **WAV, MP3, M4A/AAC, OGG, FLAC, Opus** (anything the browser can decode)
- Track name and metadata (size, container type) are shown after loading

### Microphone Recording
- One-click recording directly from the browser (`MediaRecorder` API)
- Live recording indicator with elapsed-time counter
- On stop, the recording is loaded instantly into the player and can be edited with all effects
- Requires microphone permission; uses WebM/Opus (or OGG/Opus) depending on browser support

### Real-Time Effects
| Effect | Parameters |
| --- | --- |
| 3-Band EQ | Bass, Mid, Treble (±12 dB shelving/peaking) |
| Filter | Low-Pass (200 Hz–20 kHz), High-Pass (20 Hz–2 kHz) |
| Distortion | Amount 0–100% (WaveShaper, 4x oversampled) |
| Delay | Time (50–1000 ms), Feedback (0–90%), Level |
| Reverb | Duration (0.5–5 s), Decay, Level (convolution with generated impulse) |
| Speed & Pitch | Playback speed 0.5x–2.0x, pitch tracking toggle (slower = deeper, faster = higher when off) |
| Master | Input gain (±12 dB), Output gain (−24 to +6 dB) |

Every effect can be toggled on/off independently, and all parameters are applied live while audio is playing.

### Presets
Eight one-click presets: **Flat, Bass Boost, Vocal, Concert Hall, Radio, Underwater, Slow Motion, Chipmunk**.

### Player
- Play/Pause, Stop, ±10 seconds, seek bar, volume control
- Keyboard shortcuts: `Space` = play/pause, `←` / `→` = seek 5 seconds
- Live spectrum visualizer (frequency bars with mirrored reflection)

### Export
Render the current effect chain offline and download the result:
- **WAV** — encoded natively (16-bit PCM)
- **MP3** — lamejs encoder (192 kbps)
- **M4A/AAC** — native MediaRecorder
- **OGG/Vorbis** — vorbis-encoder
- **FLAC** — flac.js
- **Opus** — native MediaRecorder

Encoder libraries are loaded from CDN on demand, only when needed. Exported file names carry a language-specific `_modified` suffix.

## Language Support (i18n)

The UI ships in **7 languages**: 🇹🇷 Türkçe (default), 🇬🇧 English, 🇩🇪 Deutsch, 🇨🇳 中文， 🇫🇷 Français, 🇮🇹 Italiano, 🇦🇿 Azərbaycanca.

- Switch anytime from the globe dropdown in the header — no reload needed
- Everything is translated: title, page `<title>`, buttons, tooltips, effect cards, parameter labels, presets, export section and all toast messages
- Dynamic content adapts too (e.g. recording file prefixes, "encoding…" progress texts)
- The choice is persisted in `localStorage` and restored on the next visit
- Each language uses an identical 73-key dictionary, so no string is missing in any locale

## Usage

1. Open `_CSND_mic.html` in any modern browser.
2. (Optional) Pick a language from the header dropdown.
3. Load an audio file via the drop zone — or record one with **Start Recording**.
4. Toggle effects on/off and adjust their sliders; press **Play** to hear changes live.
5. Try a preset for an instant sound signature.
6. Choose an export format to download the processed audio.

## Technical Notes

- **Self-contained**: one HTML file, no build step, no server. Open it directly from disk or serve it statically.
- **Signal chain**: `source → input gain → EQ → low-pass → high-pass → waveshaper → [dry + delay + reverb] → output gain → analyser → destination`, built with the Web Audio API.
- **Export rendering** uses an `OfflineAudioContext` replica of the live chain, so the downloaded file matches what you hear (including playback-speed changes).
- **Internet required at runtime** for CDN assets: Tailwind CSS, Font Awesome, Google Fonts, and the export encoders (lamejs, vorbis-encoder, flac.js). Playback itself works fully offline once assets are cached.
- Recording and microphone access require a secure context (`https://` or `localhost`); `file://` pages may not have mic permission — use a local server for microphone recording if needed.

## Browser Support

Works in all modern Chromium- and Firefox-based browsers (Chrome, Edge, Firefox, Opera). Safari supports playback and most effects; some export encoders and `MediaRecorder`-based formats (M4A/Opus) depend on the browser's codec support.

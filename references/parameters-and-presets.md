# LyricsLab Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **structured lyric writing, syllable/BPM meter alignment, AI lyrics-to-song arrangement, and synced LRC timestamp delivery** aligned with [LyricsLab Methodology](https://lyricslab.net/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Timestamp Precision (LRC)** | `[mm:ss.xx] (10 ms)` | Standard for Musixmatch, Spotify Canvas/Lyrics, and karaoke players |
| **Line Length (Pop/Hip-Hop)** | `6–12 syllables / bar` | Prevents rushed phrasing or AI vocal slurring at 90–130 BPM |
| **Section Tags** | `[Verse], [Pre-Chorus], [Chorus], [Bridge], [Outro]` | Gives AI vocal arrangement explicit dynamic lifts |
| **Character Encoding** | `UTF-8 (no BOM)` | Ensures CJK, accented Latin, and apostrophes parse cleanly |
| **Audio Loudness (Streaming)** | `-14 LUFS / -1.0 dBTP` | Matches Spotify, Apple Music, and YouTube Music normalization |
| **Chorus Hook Repetition** | `2–3x across 2:30–3:30 track` | Improves melodic memorability and listener retention |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
node -e '
const fs = require("fs");
const lines = fs.readFileSync(process.argv[1], "utf8").split(/\r?\n/);
const bad = lines.filter(l => l.trim() && !/^\[(?:\d{2}:\d{2}\.\d{2,3}|ti:|ar:|al:|by:|offset:)/.test(l));
console.log("Total lines:", lines.length, "| Invalid/untimed lines:", bad.length);
if (bad.length) console.log("Sample:", bad.slice(0, 5));
' "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (LRC (UTF-8 [mm:ss.xx] & enhanced word-level)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [LyricsLab](https://lyricslab.net).

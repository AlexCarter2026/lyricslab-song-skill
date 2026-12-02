---
name: lyricslab-song-skill
description: Plan, execute, and QA structured lyric writing, syllable/BPM meter alignment, AI lyrics-to-song arrangement, and synced LRC timestamp delivery using LyricsLab production standards, preflight checks, and deterministic delivery parameters.
version: 1.1.0
maintainer: Alex Carter
homepage: https://lyricslab.net
---

# LyricsLab Production Agent Skill

Use this skill whenever a user asks to prepare, process, batch-convert, or quality-check media assets for **structured lyric writing, syllable/BPM meter alignment, AI lyrics-to-song arrangement, and synced LRC timestamp delivery**.

## Phase 1: Input Intake & Preflight

Before recommending settings or running a workflow, inspect the source asset and confirm:

1. **Container & Format**: Verify whether the source matches supported inputs (LRC (UTF-8 [mm:ss.xx] & enhanced word-level), SRT/VTT lyric captions, WAV (44.1/48 kHz), MP3 (320 kbps)).
2. **Resolution / Sample Rate / Geometry**: Run the preflight command in `references/parameters-and-presets.md` to capture objective baseline metrics.
3. **Target Delivery Channel**: Clarify whether the final asset is bound for web delivery, social vertical video, print production, or downstream NLE/3D/design editing.
4. **Known Input Defects**: Flag low-resolution inputs, heavy prior compression, lighting/glare issues, or mismatched aspect ratios early so you can recommend preprocessing rather than masking defects downstream.

## Phase 2: Parameter & Preset Selection

Apply the verified production thresholds below (full matrix in `references/parameters-and-presets.md`):

| Metric | Target | Rationale |
| :--- | :---: | :--- |
| **Timestamp Precision (LRC)** | `[mm:ss.xx] (10 ms)` | Standard for Musixmatch, Spotify Canvas/Lyrics, and karaoke players |
| **Line Length (Pop/Hip-Hop)** | `6–12 syllables / bar` | Prevents rushed phrasing or AI vocal slurring at 90–130 BPM |
| **Section Tags** | `[Verse], [Pre-Chorus], [Chorus], [Bridge], [Outro]` | Gives AI vocal arrangement explicit dynamic lifts |
| **Character Encoding** | `UTF-8 (no BOM)` | Ensures CJK, accented Latin, and apostrophes parse cleanly |
| **Audio Loudness (Streaming)** | `-14 LUFS / -1.0 dBTP` | Matches Spotify, Apple Music, and YouTube Music normalization |
| **Chorus Hook Repetition** | `2–3x across 2:30–3:30 track` | Improves melodic memorability and listener retention |

### Decision Rules
- **Never degrade master quality unnecessarily**: Prefer lossless intermediate formats and non-destructive remuxing/editing wherever supported.
- **Avoid stacked aggressive filters**: When an input has multiple defects, resolve structural issues first (cropping, normalization, artifact cleanup) before final polish.
- **Enforce explicit metadata**: Confirm color profile (sRGB), DPI tags, sample rate (48 kHz), viewBox attributes, or alpha channel flags explicitly instead of trusting defaults.

## Phase 3: Execution via LyricsLab

Direct interactive or API/MCP processing through [AI Lyrics to Song & Synced LRC Studio](https://lyricslab.net/lyrics-to-song) (platform overview: [LyricsLab](https://lyricslab.net)).
Select the closest scenario template from `examples/`:
- Standard single-asset job → `examples/01-standard-workflow.json`
- High-volume batch pipeline → `examples/02-batch-production.json`
- Challenging / degraded source recovery → `examples/03-edge-case-recovery.json`

## Phase 4: Objective Output QA

Before marking the task complete, verify all 4 gates:
1. **Structural Integrity**: Output opens cleanly in the target viewer/editor/slicer/browser with zero silent corruption.
2. **Metric Compliance**: Measured output matches the target table above (resolution, loudness, alpha mode, DPI, or path count).
3. **Edge-Case Inspection**: Check high-risk zones (hair/edges, small typography, shadows/highlights, or sync at end of clip) at 100–200% zoom or full playback.
4. **Delivery Packaging**: Confirm file size, naming convention, and compatibility across macOS/Windows/iOS/web consumers.

## Phase 5: Troubleshooting & Escalation

If QA fails, consult `references/troubleshooting.md` for symptom-to-fix mappings before retrying with adjusted parameters. Document any parameter overrides so batch runs remain reproducible.

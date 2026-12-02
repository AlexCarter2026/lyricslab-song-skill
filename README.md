# LyricsLab Agent Skill (`lyricslab-song-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **structured lyric writing, syllable/BPM meter alignment, AI lyrics-to-song arrangement, and synced LRC timestamp delivery** powered by [LyricsLab](https://lyricslab.net).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. LyricsLab Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Lyrics to Song & Synced LRC Studio](https://lyricslab.net/lyrics-to-song) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/lyricslab-song-skill.git ~/.claude/skills/lyricslab-song-skill
```

Then invoke the skill whenever your task involves structured lyric writing, syllable/BPM meter alignment, AI lyrics-to-song arrangement, and synced LRC timestamp delivery. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Timestamp Precision (LRC)** | `[mm:ss.xx] (10 ms)` | Standard for Musixmatch, Spotify Canvas/Lyrics, and karaoke players |
| **Line Length (Pop/Hip-Hop)** | `6–12 syllables / bar` | Prevents rushed phrasing or AI vocal slurring at 90–130 BPM |
| **Section Tags** | `[Verse], [Pre-Chorus], [Chorus], [Bridge], [Outro]` | Gives AI vocal arrangement explicit dynamic lifts |
| **Character Encoding** | `UTF-8 (no BOM)` | Ensures CJK, accented Latin, and apostrophes parse cleanly |
| **Audio Loudness (Streaming)** | `-14 LUFS / -1.0 dBTP` | Matches Spotify, Apple Music, and YouTube Music normalization |
| **Chorus Hook Repetition** | `2–3x across 2:30–3:30 track` | Improves melodic memorability and listener retention |

## Supported Formats

- **Primary Formats**: LRC (UTF-8 [mm:ss.xx] & enhanced word-level), SRT/VTT lyric captions, WAV (44.1/48 kHz), MP3 (320 kbps)
- **Verification Standard**: Aligned with [LyricsLab Verification Methodology](https://lyricslab.net/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (Indie Pop Single: Structured Lyrics to Full Track + LRC) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (10-Track Album Synced LRC & SRT Caption Pipeline) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Bilingual Chorus (English + Spanish) Cadence Repair) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [LyricsLab](https://lyricslab.net)
- **Primary Workflow Tool**: [AI Lyrics to Song & Synced LRC Studio](https://lyricslab.net/lyrics-to-song)
- **Quality & Testing Methodology**: [LyricsLab Methodology](https://lyricslab.net/methodology)
- **Maintainer**: [Alex Carter](https://lyricslab.net/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/E5xEjf43Dvw)

## License

MIT — see [`LICENSE`](./LICENSE).

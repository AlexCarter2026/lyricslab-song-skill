# LyricsLab Production Troubleshooting Matrix

Common real-world failure modes encountered during **structured lyric writing, syllable/BPM meter alignment, AI lyrics-to-song arrangement, and synced LRC timestamp delivery**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Rushed or mumbled AI vocal delivery** | Overloaded 18+ syllable lines crammed into a single 4/4 bar | Split long sentences into paired 7–10 syllable phrases with natural breathing commas. |
| 2 | **Flat song structure with no chorus lift** | Missing section tags ([Chorus], [Bridge]) and uniform line rhythm | Contrast verse imagery (longer conversational lines) against punchier, shorter chorus hooks. |
| 3 | **LRC timestamps drifting out of sync after 1:30** | Audio exported with VBR MP3 header mismatch or wrong offset tag | Author LRC against CBR MP3 or lossless WAV and keep [offset:0] explicitly set. |
| 4 | **Garbled apostrophes or CJK characters in players** | Saved as Windows-1252 or UTF-8 with BOM | Always save LRC files as plain UTF-8 without BOM using LF line endings. |
| 5 | **Unintended instrumental breaks sung as gibberish** | Empty stanzas without explicit [Instrumental Break] cues | Mark non-vocal sections clearly as [Intro - 4 bars] or [Instrumental Break]. |
| 6 | **Lyric video captions overlapping mobile UI** | Multi-line captions placed in bottom 20% of 9:16 screen | Convert LRC to center-safe SRT/ASS with <= 38 characters per line. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [LyricsLab Verification Methodology](https://lyricslab.net/methodology) and test in the actual target player, slicer, browser, or print preflight tool.

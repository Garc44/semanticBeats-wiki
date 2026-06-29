# Source: Bass / Percussion Split (2026-06-08)

**Summary**: Split the `bass_percussion` pillar into two independent pillars `bass` + `percussion`, yielding the current 5-pillar set. Removed `GENRE_PRESETS`/`GENRE_NAMES`/`getGenreCode` entirely.

**Sources**: raw/2026-06-08-bass-percussion-split-design.md, raw/2026-06-08-bass-percussion-split.md.

**Last updated**: 2026-06-27

---

## What it specced

- `PILLAR_NAMES = ['drums', 'bass', 'percussion', 'melody', 'transitions']` — **current canonical set**.
- `bass` gets all 6 `rumble_*` patterns; `percussion` gets all 5 `perc_*`.
- Knob defaults: `bass {gain:0.7, cutoff:1.0, stutter:0.0}`, `percussion {gain:0.6, decay:0.12}`.
- Compiler: `bass` = gain+lpf(cutoff*1200)+degradeBy(stutter*0.4); `percussion` = gain+decay (mirrors drums).
- LLM roles: bass = "low-end movement"; percussion = "rhythmic texture — hi-hats, rides, shakers".
- Removed genre bar DOM, `loadGenre`, genre preset exports.

## Status

**Current truth.** Note `CLAUDE.md` still says `bass_percussion` — stale (flagged in source 2026-06-22-gen-browse-chips-cohesion). See [[pillar-architecture]].

## Related pages

- [[pillar-architecture]]
- [[sound-library]]
- [[2026-06-08-studio-console-refactor]]

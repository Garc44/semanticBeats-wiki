# Source: Studio Console Refactor (2026-06-08)

**Summary**: The pivotal refactor. Turned the app into a 4-channel multi-track studio console with per-track knobs and cohesion-aware LLM. Established the still-current invariants: LLM outputs IDs+modifiers only, all code in the hardcoded library, failures return null. Created `compiler.js`, deleted `patchEngine.js`+`operations.js`.

**Sources**: raw/2026-06-08-studio-console-design.md, raw/2026-06-08-studio-console-refactor.md.

**Last updated**: 2026-06-27

---

## What it specced

- **Pillar rename:** `kick→drums`, `rumble_bass→bass_percussion`, `groove→melody`, `synth_fx→transitions`.
- **Pillar object** gains `knobs`, `selectedId`, `lastMods` (persist plan so knobs recompile without re-calling the LLM).
- **soundLibrary** keys renamed; gain/decay/distort **stripped from pattern code** (now owned by knob compiler).
- **`compiler.js` (new)** — `compileTrack` chain: wrap in parens → LLM mods (`.slow`/`.fast`) → knob layer. Muted → `.gain(0)`. Always parenthesize; `.fast` not `.speed`.
- **`patchEngine.js` + `operations.js` DELETED.**
- **LLM:** `generateTransformationPlan(pillarName, prompt, currentTracksState)`; cohesion block lists other channels' active IDs; schema `{selectedId, explanation, modifications}`; `gain` removed; returns null on all failures.
- **UI:** `TRACK_KNOBS` per-pillar sliders; critical rule — read live `pillar.knobs[key] ?? default`.

## Status

Architectural foundation of the current system. See [[compiler]], [[sound-library]], [[llm-pipeline]], [[generation-mode]]. Pillars later split bass↔percussion (5 total).

## Related pages

- [[compiler]]
- [[llm-pipeline]]
- [[pillar-architecture]]
- [[2026-06-08-bass-percussion-split]]

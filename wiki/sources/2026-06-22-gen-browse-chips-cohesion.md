# Source: GEN Browse Chips + Cohesion (2026-06-22)

**Summary**: Added a browse menu of available sounds to GEN mode (chips seed the prompt, LLM still runs) and reduced cohesion failures via tag-overlap marking + a richer LLM cohesion context. Also verifies the current 5-pillar names and flags `CLAUDE.md` as stale.

**Sources**: raw/2026-06-22-gen-browse-chips-cohesion-design.md, raw/2026-06-22-gen-browse-chips-cohesion.md.

**Last updated**: 2026-06-27

---

## What it specced

- **Verified facts:** `PILLAR_NAMES = ['drums','bass','percussion','melody','transitions']` maps 1:1 to soundLibrary/EMOTION_RECIPES/TRACK_ROLES; `bass_percussion` in `CLAUDE.md` is stale; no `GENRE_PRESETS` exist (cohesion = tags).
- **GEN browse chips:** `.pillar-chips` becomes mode-aware (GEN=sound chips, TRX=emotion chips). GEN chip click **inserts pattern name into prompt + focuses** (no auto-send) — chips guide the LLM, don't bypass it.
- **`src/library/cohesion.js` (new):** `rankSoundsByCohesion` — marks `fits` if candidate tags intersect tags active in other pillars; sorts fitting first; `.chip--fits` marker.
- **Richer LLM context:** "Other active channels" lists name + tags, not just IDs.
- Refresh all GEN chips after every apply.

## Status

Current GEN behavior. Concept in [[generation-mode]]. The pillar-name verification underpins [[pillar-architecture]].

## Related pages

- [[generation-mode]]
- [[pillar-architecture]]
- [[sound-library]]

# Source: Compose Mode (2026-05-16)

**Summary**: A short-lived LLM `compose` mode that detected additive intent ("add a melody") and stacked a new structured voice onto existing code. Removed the same day by the 6-pillar refactor.

**Sources**: raw/2026-05-16-compose-mode-design.md, raw/2026-05-16-compose-mode.md.

**Last updated**: 2026-06-27

---

## What it specced

- LLM output `{ mode:"compose", voiceType, notes, style }`; validated against `STYLE_LIBRARY` and a voiceType allowlist (`melody|bass|chords|percussion`).
- `buildVoiceCode(voiceType, notes, style, intensity)` in `patchEngine.js` — default sound per voiceType, then `expandStyle` for coherence.
- `stackCode(existing, newVoice)` — inserts into existing `stack(` or wraps both.
- compose with empty `currentCode` → `null` (can't stack onto nothing).

## Status

**Removed entirely** by the 6-pillar architecture, where layering happens at the pillar level so a separate compose mode is unnecessary; `buildVoiceCode`/`stackCode` became dead code (source: 2026-05-16-6pillar-architecture-design.md). See [[2026-05-16-6pillar-architecture]] and [[pillar-architecture]].

## Related pages

- [[pillar-architecture]]
- [[2026-05-16-6pillar-architecture]]

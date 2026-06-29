# Source: Techno Refactor — Harmonic Locking + Sidechaining (2026-05-29)

**Summary**: Made the project techno-only and added two cohesion operations: `lock_to_scale` (quantize to shared root/scale) and `apply_sidechain` (gain ducking). Extended generate-mode plans to carry root/scale/tempo.

**Sources**: raw/2026-05-29-techno-refactor-design.md, raw/2026-05-29-techno-refactor.md.

**Last updated**: 2026-06-27

---

## What it specced

- `STYLE_LIBRARY` reduced to a single `techno` key; `DEFAULT_STYLE='techno'`.
- New generate plan: `{mode, style:"techno", root, scale, tempo, seedCode}`; `seedCode` must contain parens.
- LLM validation: style=techno, scales ∈ {phrygian, aeolian, dorian, minorPentatonic}, root A–G, tempo 100–160.
- `lock_to_scale` + `apply_sidechain` ops (idempotent, regex strip-then-append); handlers gain optional `context` arg.
- `app.js` holds `harmonicState`; generate sets it and `setcpm(tempo/4)`.

## Status

Detailed concept lives in [[harmonic-locking]]. Techno-only decision persisted. The operations/`STYLE_LIBRARY` machinery was later replaced by the [[compiler]], but scale/sidechain cohesion ideas carry forward.

## Related pages

- [[harmonic-locking]]
- [[llm-pipeline]]
- [[compiler]]

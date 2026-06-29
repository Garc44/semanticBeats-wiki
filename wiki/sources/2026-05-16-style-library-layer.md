# Source: Style Library Layer (2026-05-16)

**Summary**: Implementation plan inserting a deterministic style library between LLM and patchEngine. The LLM outputs `{style, target, intensity}` (no operations); `expandStyle()` converts that into a scaled operations array. Musical knowledge moves into code.

**Sources**: raw/2026-05-16-style-library-layer.md.

**Last updated**: 2026-06-27

---

## What it specced

- `src/library/styles.js` — `STYLE_LIBRARY` with 5 styles (`acid, groove, minimal, dub, breakcore`), each having `global`/per-target operation lists; `expandStyle(style, target, intensity)` scales op amounts linearly by intensity. Fallbacks: unknown style → `minimal`, unknown target → `global`, missing intensity → 0.5.
- `src/llm.js` — new transform schema `{mode, style, target, intensity}`; validation requires `style` string + `intensity` number.
- `app.js` — transform path calls `applyTransformation(code, { operations: expandStyle(...) })`.

## Status

Superseded. The non-techno styles were removed (source: 2026-05-29-techno-refactor-design.md, see [[harmonic-locking]]); `styles.js` was later deleted as dead code (source: 2026-06-01-4-pillar-restructure-design.md), and the whole operations/expandStyle approach gave way to the [[compiler]] knob+transform model.

## Related pages

- [[llm-pipeline]]
- [[compiler]]
- [[harmonic-locking]]

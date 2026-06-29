# Source: Semantic Transform Pipeline (2026-05-16)

**Summary**: Implementation plan (TDD) that replaced the 2-call classify→generate pipeline with a single `generateTransformationPlan()` returning structured JSON, applied deterministically by a new `patchEngine.js` and guarded by `validate.js`. The pivot to "LLM plans, code applies."

**Sources**: raw/2026-05-16-semantic-transform-pipeline.md.

**Last updated**: 2026-06-27

---

## What it specced

Task-by-task plan (Vitest TDD) creating:

- `src/operations.js` — closed `ALLOWED_OPERATIONS` vocab (`increase_resonance, decrease_cutoff, add_delay, add_distortion, increase_density, simplify_pattern, increase_reverb, reduce_reverb, increase_filter_motion`) + regex `OPERATION_HANDLERS` that adjust-or-append `.method(N)` with clamp.
- `src/validate.js` — `validateCode()` checks empty, markdown fences, balanced parens, and an `ALLOWED_STRUDEL_FUNCTIONS` allowlist. Still in use; see [[strudel-engine]].
- `src/patchEngine.js` — `applyTransformation(code, plan)` reduces operations onto code; `generateSeed(plan)` for generate mode.
- `src/llm.js` — removes `classifyIntent`/`generateCode`, adds `generateTransformationPlan` returning `{mode, operations}`; keeps `autoFixCode`.

Two modes: `transform` (modify existing) / `generate` (LLM gives minimal seed, engine applies ops).

## Status

`validate.js` survives. `operations.js` + `patchEngine.js` were later **deleted** and replaced by `compiler.js` (source: 2026-06-08-studio-console-design.md). See [[compiler]] and [[llm-pipeline]].

## Related pages

- [[llm-pipeline]]
- [[compiler]]
- [[2026-05-16-style-library-layer]]

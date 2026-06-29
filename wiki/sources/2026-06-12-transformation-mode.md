# Source: Transformation Mode (2026-06-12)

**Summary**: Added TRX mode — cumulative live effects via state-object merging. LLM returns a flat `{transformId: value}` patch into `pillar.transforms`; the compiler recompiles from base pattern + transforms in a fixed signal-chain order. Per-pillar GEN/TRX toggle.

**Sources**: raw/2026-06-12-transformation-mode-design.md, raw/2026-06-12-transformation-mode.md.

**Last updated**: 2026-06-27

---

## What it specced

- **`transformationsLibrary.js` (new)** — `TRANSFORMS` registry (numeric/enum/boolean), `PILLAR_TRANSFORMS` manifest, `getTransformsForPillar()`.
- **`pillar.transforms: {}`** field; `mergeLlmTransformPatch` (pillar-aware key guard + false/null→delete).
- **`compiler.js`** — `applyTransforms` after `applyKnobs`, `DETERMINISTIC_AUDIO_CHAIN` order: structural → timbre → filters → spatial(last).
- **`llm.js`** — `generateTransformPatch(pillarName, prompt, pillar)`; receives `{id,name,tags}` + current transforms + available transforms; **never raw code** (avoids syntax creep).
- **UI** — `pillar.mode` toggle routes `handlePillarSend`.

## Status

Current. State-merge (not string-append) is the durable design. Concept in [[transformation-mode]]; chips/recipes built on top ([[2026-06-14-trx-mode-guided-ui]], [[emotion-recipes]]).

## Related pages

- [[transformation-mode]]
- [[compiler]]
- [[emotion-recipes]]

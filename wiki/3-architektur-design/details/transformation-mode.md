# Transformation Mode (TRX)

**Summary**: TRX mode tweaks *how* a pillar's active sound sounds — layering effects cumulatively like turning knobs on a console. The LLM (or a chip/recipe) returns a flat `{transformId: value}` patch that merges into `pillar.transforms`; the [[compiler]] recompiles from base pattern + current transforms.

**Sources**: 2026-06-12-transformation-mode-design.md, 2026-06-14-trx-mode-guided-ui-design.md.

**Last updated**: 2026-06-27

---

## Core idea: state-object merging, not string appending

The LLM returns a JSON patch. It merges into a flat `pillar.transforms` object. The compiler always recompiles from base pattern + current transforms — so reverb persists when you later add glitch (cumulative UX), but there is no string drift or unbounded growth (one-shot backend). The LLM writes transform IDs + values only, never code (source: 2026-06-12-transformation-mode-design.md). See [[llm-pipeline]].

## Library: `transformationsLibrary.js`

A flat `TRANSFORMS` registry + per-pillar manifest (source: 2026-06-12-transformation-mode-design.md).

```js
TRANSFORMS = {
  lopass:{ method:'lpf', type:'numeric', min:100, max:18000, ... },
  reverb:{ method:'room', type:'numeric', min:0, max:1, ... },
  reverse:{ method:'rev', type:'boolean', compiled:'rev()', ... },
  vowel:{ method:'vowel', type:'enum', values:['a','e','i','o','u'], ... },
  ...
};
PILLAR_TRANSFORMS = { drums:[...], bass:[...], percussion:[...], melody:[...], transitions:[...] };
getTransformsForPillar(name) // → only valid transforms for that pillar
```

Types: `numeric` (range-clamped), `enum` (fixed values), `boolean` (compiled snippet like `jux(rev)`).

## Merge guard (B layer)

`mergeLlmTransformPatch(pillar, llmPatch)` in `app.js` (source: 2026-06-12-transformation-mode-design.md):

```js
for (const [id, value] of Object.entries(llmPatch)) {
  if (!allowed.includes(id)) continue;           // pillar-aware key validation
  if (value === null || value === false) delete pillar.transforms[id];  // normalize off
  else pillar.transforms[id] = value;
}
```

Two guards: pillar-legal keys only, and `false`/`null` → deletion. Part of the deterministic guard set, see [[llm-pipeline]].

## Compiler integration

`compileTrack` calls `applyTransforms(code, pillar.transforms)` after the knob layer, appending effects in the fixed [[compiler]] signal-chain order (structural → timbre → filters → spatial).

## LLM call

`generateTransformPatch(pillarName, userPrompt, pillar)` receives `activePattern {id,name,tags}`, `currentTransforms` (so it can adjust relatively), and `available` transforms — **never raw code**. Returns a flat `{transformId: value}` patch; null to deactivate, omit to leave unchanged.

## Guided UI: chips

TRX mode replaces the bare text box with one-tap chips that auto-send (source: 2026-06-14-trx-mode-guided-ui-design.md):

- Originally **tech-label chips** (`+ reverb`, `+ crush`) — each fires a text prompt to `generateTransformPatch`. Removal via natural language ("remove reverb" → LLM sets `null`).
- Later replaced by **emotion chips** (deterministic, LLM-bypass). See [[emotion-recipes]].

GEN/TRX toggle per pillar (`pillar.mode`, defaults `'generation'`); `handlePillarSend` routes by mode. Free-text input stays for power users.

## Related pages

- [[generation-mode]]
- [[emotion-recipes]]
- [[compiler]]
- [[llm-pipeline]]

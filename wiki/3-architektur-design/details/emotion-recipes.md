# Emotion Recipes

**Summary**: Amateur-friendly TRX chips labelled by *emotion* (Dark, Dreamy, Gritty…) instead of technical effects. Each maps to a curated, per-pillar effect recipe at tuned values. Clicking replaces the pillar's transform state — deterministic, instant, offline, bypassing the LLM entirely.

**Sources**: 2026-06-22-emotion-recipes-design.md.

**Last updated**: 2026-06-27

---

## Problem solved

A zero-experience user does not know what `+ reverb` or `+ crush` does. Picking an *emotion* lets amateurs apply musically intentional transforms without understanding audio effects (source: 2026-06-22-emotion-recipes-design.md). Replaces the tech-label chips of [[transformation-mode]].

## Design (locked decisions)

- **Recipe depth:** emotion = multi-effect recipe at tuned values (not a 1:1 rename of one effect).
- **Scope:** per-pillar — the same emotion sounds different per pillar.
- **Coverage:** curated ~4-6 emotions per pillar, not all 12 everywhere.
- **Click behavior:** **replace** — clears prior effects, sets a clean known sound.
- **Path:** bypasses both the LLM and `parseDirectCommand`. Text box stays for power users.

## 12-emotion vocabulary

Dreamy, Dark, Gritty, Spacey, Frantic, Hypnotic, Vintage, Airy, Liquid, Broken, Bouncy, Industrial. Each maps to an effect direction (e.g. Dark = deep lopass + slow_down + shape; Spacey = big reverb + room_size + jux_rev + echo). Every emotion appears on at least one pillar; effects a pillar disallows are dropped.

## Components

`src/library/emotionsLibrary.js` (new):
```js
EMOTION_RECIPES = {
  drums: [ { id:'dark', label:'Dark', transforms:{ lopass:600, shape:0.3 } }, ... ],
  bass: [...], melody: [...], transitions: [...],
};
getEmotionsForPillar(name) // → recipes or []
```
Recipe shape `{ id, label, transforms:{ [effectId]: value }, description? }`. Each recipe's effects MUST be a subset of `PILLAR_TRANSFORMS[pillar]` with values in the effect's `min`/`max` (enforced by tests, not at runtime).

`applyEmotionRecipe(pillar, recipe)` in `transformationsLibrary.js`: `pillar.transforms = { ...recipe.transforms }` — replace semantics, sits beside `mergeLlmTransformPatch`.

## Data flow

```
emotion chip click → onEmotion(recipeId)
  → handleEmotion: lookup recipe → applyEmotionRecipe (replace) → compileTrack
  → addPillarPreviewMessage (apply → play | dismiss → restore prevTransforms)
```

No LLM, no `parseDirectCommand`. Preview/apply/revert mechanics are identical to the existing TRX path. `handleEmotion` snapshots `prevTransforms` and restores it if `compileTrack` returns `''` or on dismiss.

## Related pages

- [[transformation-mode]]
- [[compiler]]
- [[generation-mode]]

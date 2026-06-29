# Source: Emotion Recipes (2026-06-22)

**Summary**: Replaced TRX tech-label chips with emotion chips (Dark, Dreamy, Gritty…). Each emotion = a curated per-pillar effect recipe at tuned values. Clicking replaces the pillar's transform state — deterministic, LLM-bypass.

**Sources**: raw/2026-06-22-emotion-recipes-design.md, raw/2026-06-22-emotion-recipes.md.

**Last updated**: 2026-06-27

---

## What it specced

- 12-emotion vocab; ~4-6 curated per pillar (subset of `PILLAR_TRANSFORMS[pillar]`, values in range).
- `src/library/emotionsLibrary.js` (new) — `EMOTION_RECIPES` `{ id, label, transforms, description? }`; `getEmotionsForPillar()`.
- `applyEmotionRecipe(pillar, recipe)` — replace semantics (`pillar.transforms = {...recipe.transforms}`).
- `app.js` `handleEmotion(pillarName, recipeId)` — snapshot prevTransforms → apply → compileTrack → preview/apply/revert. No LLM, no `parseDirectCommand`.
- `ui.js` — delete `TRX_CHIPS`; drive chips from `getEmotionsForPillar`; click → `onEmotion(recipe.id)`.

## Status

Current TRX chip path. Concept in [[emotion-recipes]]. Replaces [[2026-06-14-trx-mode-guided-ui]] tech chips.

## Related pages

- [[emotion-recipes]]
- [[transformation-mode]]
- [[2026-06-14-trx-mode-guided-ui]]

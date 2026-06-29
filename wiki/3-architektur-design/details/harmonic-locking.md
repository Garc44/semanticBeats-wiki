# Harmonic Locking & Sidechaining

**Summary**: Two architectural operations from the techno refactor that enforce musical cohesion: `lock_to_scale` quantizes notes to a shared root/scale, and `apply_sidechain` ducks a layer's gain to the kick. Introduced alongside the decision to make the project techno-only.

**Sources**: 2026-05-29-techno-refactor-design.md.

**Last updated**: 2026-06-27

---

## Context

The techno refactor removed all non-techno styles and added harmonic/spatial cohesion enforcement (source: 2026-05-29-techno-refactor-design.md). `STYLE_LIBRARY` collapsed to a single `techno` key; `DEFAULT_STYLE = 'techno'`. This is from the operations-era architecture (pre-[[compiler]] rewrite); the operations themselves illustrate the cohesion concept that later modes inherit.

## `harmonicState`

`app.js` holds `let harmonicState = { root: null, scale: null }`. Generate mode sets it from the plan and applies tempo:

```js
harmonicState = { root: plan.root, scale: plan.scale };
setcpm(plan.tempo / 4);  // 128 BPM → setcpm(32), one cycle = 4 beats
```

Passed explicitly to every operation: `applyTransformation(code, plan, harmonicState)`.

## `lock_to_scale`

- Strips existing `.scale(...)`/`.quantise(...)` via regex, then appends `.quantise(scale("${root}:${scale}"))`.
- No-op if `harmonicState` or `root` is `null` — so running transform before any generate silently skips, never crashes.
- Idempotent.
- Must appear in each target layer that needs it (layers processed independently).

## `apply_sidechain`

- Strips existing `.gain(...)`, then appends a ducked gain pattern.
- `duckedVolume = round2(1 - amount * 0.95)` → e.g. amount 0.8 yields `.gain("0.24 1 1 1")` (kick-synced pumping).
- Idempotent.

## Generate-mode plan shape (techno)

```js
{ mode:"generate", style:"techno",
  root:"G",          // A–G
  scale:"aeolian",   // phrygian | aeolian | dorian | minorPentatonic
  tempo:128,         // integer 100–160
  seedCode:'s("bd ~ bd ~")' }
```

`seedCode` must contain at least one `(` and `)` (early reject of malformed LLM output). Handlers gained an optional third `context` arg; only `lock_to_scale` reads it.

## Related pages

- [[compiler]]
- [[llm-pipeline]]
- [[generation-mode]]

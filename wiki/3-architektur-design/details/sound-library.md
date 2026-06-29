# Sound Library

**Summary**: `src/library/soundLibrary.js` is the hardcoded catalog of all Strudel patterns, keyed by pillar. The LLM selects from it by ID; it never generates pattern code. This is the project's core guardrail.

**Sources**: 2026-06-08-studio-console-design.md, 2026-05-19-synthesis-refactor-design.md, 2026-06-01-authentic-samples-design.md, 2026-06-22-gen-browse-chips-cohesion-design.md.

**Last updated**: 2026-06-27

---

## Shape

```js
export const soundLibrary = {
  drums:       [ { id, name, tags: [...], code, initialTransforms }, ... ],
  bass:        [ ... ],
  percussion:  [ ... ],
  melody:      [ ... ],
  transitions: [ ... ],
};
```

Keys map 1:1 to `PILLAR_NAMES` (source: 2026-06-22-gen-browse-chips-cohesion-design.md). Each pattern is selectable by `id`, displayed by `name`, and matched for cohesion by `tags`. See [[pillar-architecture]].

## Why hardcoded

The [[llm-pipeline]] outputs only a `selectedId`; the actual Strudel string lives here. This keeps generated audio always valid and on-style, and stops the LLM from hallucinating broken code (source: 2026-06-08-studio-console-design.md).

## Knobs/gain stripped from patterns

After the studio-console refactor, `gain`, `decay`, and `distort` were removed from individual pattern strings — those are owned exclusively by the [[compiler]] knob layer. Pattern code is now pure structure (source: 2026-06-08-studio-console-design.md).

Example current pattern:
```js
{ id: "kick_sine_44", name: "Sine Kick 4/4",
  tags: ["kick","pounding","heavy","hypnotic"],
  code: `s("bd:0*4").bank("RolandTR909")` }
```

## Sound source history

The `code` strings were rewritten twice without changing the library's structure:

1. **Synthesis** (source: 2026-05-19-synthesis-refactor-design.md): oscillator chains, `SYNTH_DRUMS` lookup. Multi-voice comma patterns became inline `stack()` calls.
2. **Authentic samples** (source: 2026-06-01-authentic-samples-design.md): drums → `.bank("RolandTR909"/"RolandTR808")`, pitched → `moog`/`bass`/`juno`/`fm`/`arpy`/`pad`. See [[strudel-engine]] for the sample-pack details.

Because patterns are data, both rewrites touched only `soundLibrary.js` — no engine or logic changes.

## Genre presets — removed

Early versions had `GENRE_PRESETS` / `GENRE_NAMES` / `getGenreCode` (sources: 2026-06-01-4-pillar-restructure-design.md, 2026-06-08-studio-console-design.md). These were **deleted** in the bass/percussion split (source: 2026-06-08-bass-percussion-split-design.md). Cohesion is now tag-based, not preset-based (source: 2026-06-22-gen-browse-chips-cohesion-design.md). See [[generation-mode]].

## Related pages

- [[pillar-architecture]]
- [[compiler]]
- [[strudel-engine]]
- [[generation-mode]]

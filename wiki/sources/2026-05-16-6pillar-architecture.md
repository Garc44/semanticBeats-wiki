# Source: 6-Pillar Modular Architecture (2026-05-16)

**Summary**: Refactor from single-input to 6 pillars (`foundation, bassline, percussion, melody, atmosphere, fx`), each with isolated LLM context and code, combined into one `stack()` modulated by global sliders. Birth of the pillar model.

**Sources**: raw/2026-05-16-6pillar-architecture-design.md, raw/2026-05-16-6pillar-architecture.md.

**Last updated**: 2026-06-27

---

## What it specced

- `pillars[]` (name, code, muted, history) + `globalState` (tempo, masterVolume, masterFilter, intensity, isPlaying, soloedPillar).
- `rebuildStack()` — pure function; filters active pillars (solo/mute/non-empty), wraps in `stack()`, appends master chain `.cps().gain().lpf().shape()`.
- Per-pillar LLM: `generateTransformationPlan(currentCode, prompt, history, intensityHint)`; pillar name injected into system prompt.
- Mode rule: empty pillar → generate, non-empty → transform. **Removed `compose` mode** (each pillar IS a layer now).
- UI: horizontal pillar cards + global slider row; sliders debounced 50ms.

## Status

Pillar concept survives and evolves heavily — see [[pillar-architecture]]. The specific 6 names and global intensity/filter sliders were later replaced (4-pillar restructure, studio-console).

## Related pages

- [[pillar-architecture]]
- [[2026-06-01-4-pillar-restructure]]
- [[ui-design]]

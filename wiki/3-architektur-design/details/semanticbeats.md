# SemanticBeats

**Summary**: Browser webapp that turns natural language into live techno. The user types prompts or taps chips; a local LLM selects patterns and effects; Strudel plays the result in the browser. Codebase folder name is `musicAgent`.

**Sources**: 2026-05-15-strudel-ai-companion.md, 2026-06-08-studio-console-design.md, 2026-06-22-onboarding.md, and all design specs in `raw/`.

**Last updated**: 2026-06-27

---

## What it is

A client-side Vanilla JS SPA (Vite, ES modules, Vitest tests). No backend. Audio runs entirely in-browser via the [[strudel-engine]]. Musical intent is interpreted by a local LLM (Ollama); see [[llm-pipeline]].

The welcome card brands it "SEMANTIC BEATS" (source: 2026-06-22-onboarding.md). The repo/folder is `musicAgent` — both names refer to the same project.

## Core mental model

The track is split into independent **layers** (pillars). The user works one layer at a time:

1. **Pick a layer's sound** — Generation mode, see [[generation-mode]]
2. **Tweak it by feel or words** — Transformation mode, see [[transformation-mode]] and [[emotion-recipes]]
3. **Play** — all layers combine into one Strudel `stack()`

(source: 2026-06-22-onboarding.md)

## Architectural invariants (current)

Established by the studio-console refactor (source: 2026-06-08-studio-console-design.md) and never reverted:

- **The LLM never writes raw code.** It outputs only pattern IDs + structural modifiers (Generation) or effect transform patches (Transformation). All Strudel code lives in the hardcoded [[sound-library]].
- **All LLM failures return `null`, never throw.** Every layer downstream tolerates `null`.
- **Compilation is deterministic.** Base pattern → modifiers → knobs → transforms, recompiled from state each time. See [[compiler]].

> Earlier versions (May 2026) DID let the LLM write raw Strudel code (source: 2026-05-15-strudel-ai-companion.md). The semantic pipeline (source: 2026-05-16-semantic-transform-pipeline.md) moved to JSON plans; studio-console removed code generation entirely.

## Subsystems

| Subsystem | Page |
|---|---|
| Layer/track model | [[pillar-architecture]] |
| Audio playback | [[strudel-engine]] |
| LLM backend & contract | [[llm-pipeline]] |
| Hardcoded pattern catalog | [[sound-library]] |
| Deterministic code builder | [[compiler]] |
| Pick-a-pattern mode | [[generation-mode]] |
| Effects mode | [[transformation-mode]] |
| Amateur effect presets | [[emotion-recipes]] |
| Scale/sidechain cohesion | [[harmonic-locking]] |
| Visual theme | [[ui-design]] |
| First-run tour | [[onboarding]] |

## Timeline

See [[log.md]] and the [[index]] for the full chronological list of design specs (2026-05-15 → 2026-06-22).

## Related pages

- [[pillar-architecture]]
- [[llm-pipeline]]
- [[index]]

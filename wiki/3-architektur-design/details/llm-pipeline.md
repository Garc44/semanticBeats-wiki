# LLM Pipeline

**Summary**: The LLM interprets musical intent. Its role narrowed over time from writing raw code to emitting only structured JSON (pattern IDs + modifiers, or effect patches). Backend churned: llama3 → classify/generate → Gemini (reverted) → Ollama `qwen2.5:7b`.

**Sources**: 2026-05-15-strudel-ai-companion-design.md, 2026-05-15-llm-classify-generate-design.md, 2026-05-16-semantic-transform-pipeline.md, 2026-06-08-studio-console-design.md, 2026-06-12-transformation-mode-design.md, 2026-06-14-gemini-llm-swap-design.md.

**Last updated**: 2026-06-27

---

## Current contract

`src/llm.js` exports keep stable signatures so `app.js`, the compiler, and the guard layer stay untouched (source: 2026-06-14-gemini-llm-swap-design.md):

- `generateTransformationPlan(pillarName, userPrompt, currentTracksState)` → plan or `null` — Generation mode pattern pick. See [[generation-mode]].
- `generateTransformPatch(pillarName, userPrompt, pillar)` → patch object or `null` — Transformation mode effect patch. See [[transformation-mode]].
- `autoFixCode(brokenCode, errorMsg)` → string; throws on HTTP error.

**Two hard rules:** the LLM outputs only IDs/modifiers/transform values, never raw Strudel code; every path returns `null` on any failure and never throws (source: 2026-06-08-studio-console-design.md).

## Backend (current): local Ollama

`qwen2.5:7b` via Ollama `POST http://localhost:11434/api/chat`, `stream:false`. CORS needs `OLLAMA_ORIGINS="*" ollama serve`. Free, unlimited, offline. A capable 7-8B model fixed the intent-mapping quality that the original 3B flailed on (source: 2026-06-14-gemini-llm-swap-design.md).

## Deterministic guards around the LLM

Two non-LLM layers protect output quality (source: 2026-06-14-gemini-llm-swap-design.md):

- **A — `parseDirectCommand`**: runs *before* any LLM call. Instant, offline, deterministic for explicit commands ("set reverb 0.5"). Clamps to range.
- **B — `mergeLlmTransformPatch`**: drops keys not in `PILLAR_TRANSFORMS`, normalizes `false`/`null`/zero to deletion. See [[transformation-mode]].
- **`validate.js` / `validatePlan`**: enforces numeric ranges and that `selectedId` is in catalog.

Plus [[emotion-recipes]], which bypass the LLM entirely with hardcoded effect presets.

## Evolution

| Date | LLM design | Source |
|---|---|---|
| 2026-05-15 | llama3 writes raw Strudel code, single call, full chat history | strudel-ai-companion |
| 2026-05-15 | 2-call: `classifyIntent` → `generateCode` + `autoFixCode` retry | llm-classify-generate |
| 2026-05-16 | collapse to single `generateTransformationPlan` returning `{mode, operations}` JSON; deterministic `patchEngine` applies it | semantic-transform-pipeline |
| 2026-05-16 | LLM outputs `{style, target, intensity}`; `expandStyle` library makes operations | style-library-layer |
| 2026-06-08 | LLM outputs `selectedId` + modifiers only; cohesion context of other channels | studio-console |
| 2026-06-12 | adds `generateTransformPatch` for effect patches | transformation-mode |
| 2026-06-14 | **Gemini swap — built then REVERTED** | gemini-llm-swap |

### The Gemini detour

Gemini was implemented and gave good quality, but the account's real free-tier quota was **20 requests/day** (not the 250/1500 the cheatsheets claimed). For a click-driven toy where every tap is a call, that's dead on arrival. Reverted to local Ollama with the larger `qwen2.5:7b`. All provider-agnostic gains were kept: producer-role prompts, few-shot examples, `parseDirectCommand`, zero-drop merge guards, structured-output schemas (source: 2026-06-14-gemini-llm-swap-design.md). Restore point before the work: commit `0d84d93`.

## Why the LLM never sees raw code

Passing raw Strudel code makes a small model more likely to return code instead of JSON ("syntax creep"), and raw note arrays carry no artistic context. The LLM gets pattern `{id, name, tags}` and current transforms instead (source: 2026-06-12-transformation-mode-design.md).

## Related pages

- [[generation-mode]]
- [[transformation-mode]]
- [[compiler]]
- [[semanticbeats]]

# Source: Gemini LLM Swap (2026-06-14)

**Summary**: Built then REVERTED. Replaced local Ollama with Google Gemini for quality, but the real free-tier quota was 20 requests/day — unusable for a click-driven toy. Reverted to local Ollama with a larger `qwen2.5:7b`. Provider-agnostic improvements were kept. (Design doc only — no paired implementation spec.)

**Sources**: raw/2026-06-14-gemini-llm-swap-design.md.

**Last updated**: 2026-06-27

---

## What it specced (and what happened)

- Endpoint `generativelanguage.googleapis.com/v1beta/.../generateContent`, key via `VITE_GEMINI_API_KEY` (browser, personal/local only).
- Kept public export signatures (`generateTransformationPlan`, `generateTransformPatch`, `autoFixCode`) so `app.js`/compiler/guards stayed untouched — `src/llm.js` internals only.
- Gemini `responseSchema` is an OpenAPI subset (nullable, no reliable min/max) → leaned on runtime guards (`validatePlan`, `mergeLlmTransformPatch`, `parseDirectCommand`).
- **Outcome:** good quality, but 20 RPD quota = dead on arrival. **Reverted to Ollama `qwen2.5:7b`** (free, unlimited, offline). 7-8B fixed the 3B's intent-mapping flailing.
- **Kept:** producer-role prompts, few-shot examples, `parseDirectCommand` (A), merge guards (B), structured-output schemas (now Ollama JSON-Schema `format`).
- Restore point before this work: commit `0d84d93`.

## Status

Reverted; retained as an investigation record. Current backend = Ollama `qwen2.5:7b`. See [[llm-pipeline]].

## Related pages

- [[llm-pipeline]]
- [[transformation-mode]]

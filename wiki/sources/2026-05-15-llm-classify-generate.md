# Source: LLM Classify → Generate Pipeline (2026-05-15)

**Summary**: Two-step LLM pipeline — classify intent first, then generate code from a precise spec — plus a one-shot `autoFixCode` retry on Strudel errors. Targets bad code (A) and vague intent (C).

**Sources**: raw/2026-05-15-llm-classify-generate-design.md, raw/2026-05-15-llm-classify-generate.md.

**Last updated**: 2026-06-27

---

## What it specced

- `classifyIntent(currentCode, userPrompt)` → `{ interpretation, strudelFunctions, preserve }` JSON, or `null` on parse fail (→ fallback).
- `generateCode(history, currentCode, userPrompt, classification?)` — injects the classification as "Do exactly / Use / Preserve" instructions; falls back to plain prompt if `null`.
- `autoFixCode(code, errorMessage)` — single minimal call, no history, returns fixed code. One retry only.
- Status labels: Interpreting… → Thinking…

## Status

Superseded by the single-call semantic pipeline 1 day later (see source [[2026-05-16-semantic-transform-pipeline]]). `autoFixCode` survived and is still in use. See [[llm-pipeline]].

## Related pages

- [[llm-pipeline]]
- [[2026-05-16-semantic-transform-pipeline]]

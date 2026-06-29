# Source: Strudel AI Companion (2026-05-15)

**Summary**: The original spec. A 2-panel browser app (chat + live code) where llama3 modifies a playing Strudel loop from natural language. Foundation that everything later supersedes.

**Sources**: raw/2026-05-15-strudel-ai-companion-design.md, raw/2026-05-15-strudel-ai-companion.md.

**Last updated**: 2026-06-27

---

## What it specced

- Modules: `app.js` (shared state), `strudel.js`, `llm.js`, `ui.js`, `index.html`, `style.css`.
- Shared state: `conversationHistory[]`, `currentCode`, `pendingCode`, `isPlaying`.
- LLM: Ollama `llama3:latest` via `/api/chat`, `stream:false`, full chat history each turn. **The LLM wrote raw Strudel code directly** — later removed entirely (see [[llm-pipeline]]).
- Curated ~450-token Strudel system prompt (the mini-notation/effects reference now summarized in [[strudel-engine]]).
- UI: split chat/code panels, preview bubble with Apply/Dismiss, error → revert to `currentCode`.
- CORS fix documented: `OLLAMA_ORIGINS="*" ollama serve`.

## Status

Superseded. Single-input model replaced by [[pillar-architecture]]; raw-code generation replaced by the [[llm-pipeline]] JSON-plan contract.

## Related pages

- [[semanticbeats]]
- [[strudel-engine]]
- [[llm-pipeline]]

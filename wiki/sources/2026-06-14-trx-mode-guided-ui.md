# Source: TRX Mode — Guided UI (2026-06-14)

**Summary**: Made Transformation Mode usable for non-technical users by replacing the bare text input with one-tap suggestion chips that auto-send to the LLM. Active transforms shown in chat; removal via natural language.

**Sources**: raw/2026-06-14-trx-mode-guided-ui-design.md, raw/2026-06-14-trx-mode-guided-ui.md.

**Last updated**: 2026-06-27

---

## What it specced

- `TRX_CHIPS` per pillar — tech-label chips (`+ reverb`, `+ glitchy`, `+ darker`, …); each has `{label, prompt}`. Click fires `onSend(chip.prompt)` to `generateTransformPatch` (no confirmation).
- `.pillar-chips` row between chat and input; shown only in TRX mode (`updatePillarMode` toggles display).
- Removal: user types "remove reverb" → LLM sets that transform to `null`.
- Only `ui.js` changes — chips fire existing LLM path.

## Status

Superseded 8 days later: `TRX_CHIPS` tech labels replaced by deterministic [[emotion-recipes]] (source: 2026-06-22-emotion-recipes-design.md). The chip-row mechanism itself persists. See [[transformation-mode]].

## Related pages

- [[transformation-mode]]
- [[emotion-recipes]]

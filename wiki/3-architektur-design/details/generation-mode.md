# Generation Mode (GEN)

**Summary**: GEN mode picks *which sound* a pillar plays. The LLM selects a pattern ID from the pillar's [[sound-library]] catalog, aware of what the other channels play (cohesion). Browse chips let the user discover and seed prompts.

**Sources**: 2026-06-08-studio-console-design.md, 2026-06-22-gen-browse-chips-cohesion-design.md.

**Last updated**: 2026-06-27

---

## Flow

```
user prompt (or browse-chip-seeded prompt)
  → generateTransformationPlan(pillarName, prompt, currentTracksState)
  → plan { selectedId, explanation, modifications:{ speed, slowdown } }
  → compileTrack → preview → apply → rebuildStack → play
```

The LLM returns a `selectedId` from `soundLibrary[pillarName]` plus optional structural `modifications`; the [[compiler]] turns it into code. Returns `null` on any failure. See [[llm-pipeline]].

### Validation (returns `null` on any)
- JSON malformed / not object
- `selectedId` not a string or not in `soundLibrary[pillarName]`
- `modifications.speed` outside `[0.25, 4.0]`
- `modifications.slowdown` not integer or `< 1`

(source: 2026-06-08-studio-console-design.md). `gain` was removed from the schema — gain is a knob, owned by the [[compiler]].

## Cohesion

The LLM's worst failure is picking a sound that clashes with the other tracks. Two fixes (source: 2026-06-22-gen-browse-chips-cohesion-design.md):

- **Richer LLM context:** the "Other active channels" block lists each active pattern's `name` + `tags`, not just raw IDs:
  ```
  - drums: 909 Ghost Pulse [techno, minimal, dark]
  - bass: Industrial Sub-Slinker [sub, industrial, dark]
  ```
- **Visual marking:** `src/library/cohesion.js` `rankSoundsByCohesion(pillarName, currentTracksState)` — a pure module that marks a candidate as `fits` if its tags intersect the union of tags active in *other* pillars, and sorts fitting sounds first. Fitting chips get a `.chip--fits` accent marker.

Cohesion is a coarse tag-overlap heuristic (binary fits/no), deliberately not weighted scoring.

## Browse chips

The `.pillar-chips` row is mode-aware (source: 2026-06-22-gen-browse-chips-cohesion-design.md):

- **GEN mode** → one chip per `soundLibrary[pillar.name]` entry (label = pattern name, tooltip = tags).
- **TRX mode** → emotion chips. See [[emotion-recipes]].

GEN chip click **inserts the pattern name into the prompt input and focuses it** — no auto-send. The user edits then sends, so the LLM still runs. This is intentional: the project is "LLM-in-the-middle"; GEN chips *guide* the LLM, they don't bypass it (contrast the deterministic [[emotion-recipes]] path).

GEN chips re-render after every apply across all pillars, so cohesion marks stay current as the mix changes.

## Related pages

- [[transformation-mode]]
- [[sound-library]]
- [[llm-pipeline]]
- [[pillar-architecture]]

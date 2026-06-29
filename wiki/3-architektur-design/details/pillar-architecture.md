# Pillar Architecture

**Summary**: The track is divided into independent "pillars" (layers/channels), each with its own pattern, effect knobs, LLM context, and mute/solo state. All active pillars combine into a single Strudel `stack()`. The pillar set changed five times across the project.

**Sources**: 2026-05-16-6pillar-architecture-design.md, 2026-06-01-4-pillar-restructure-design.md, 2026-06-08-studio-console-design.md, 2026-06-08-bass-percussion-split-design.md, 2026-06-22-gen-browse-chips-cohesion-design.md.

**Last updated**: 2026-06-27

---

## Current pillar set (canonical)

```
PILLAR_NAMES = ['drums', 'bass', 'percussion', 'melody', 'transitions']
```

Five pillars, set by the bass/percussion split (source: 2026-06-08-bass-percussion-split-design.md) and confirmed as the live truth (source: 2026-06-22-gen-browse-chips-cohesion-design.md, "key facts verified").

> ⚠ `CLAUDE.md` still lists `bass_percussion` — **stale**. The 06-22 doc explicitly flags this. Current is `bass` + `percussion` as two separate pillars.

### Roles

| Pillar | Role |
|---|---|
| `drums` | rhythmic foundation — kicks, claps, hats |
| `bass` | low-end movement — bass lines, sub, rumble |
| `percussion` | rhythmic texture — hi-hats, rides, shakers |
| `melody` | harmonic content — synths, arps, leads |
| `transitions` | atmosphere and tension — sweeps, fx, build/drop |

(sources: 2026-06-08-bass-percussion-split-design.md, 2026-06-08-studio-console-design.md)

## Pillar object shape (current)

```js
{
  name, code: '', muted: false, history: [],
  selectedId: null,        // active pattern id from soundLibrary
  lastMods: {},            // LLM structural modifiers, persisted for knob recompile
  knobs: { ...defaults },  // per-track effect knobs
  transforms: {},          // LLM/emotion-owned effect patch (TRX mode)
  mode: 'generation',      // 'generation' | 'transformation'
  vizType: null,
}
```

(sources: 2026-06-08-studio-console-design.md, 2026-06-12-transformation-mode-design.md)

`selectedId` + `lastMods` let knob changes recompile without re-calling the LLM. See [[compiler]].

## Combining: `rebuildStack`

All pillars with non-empty code stack together. Key rule changes over time:

- Muted tracks compile to `.gain(0)` rather than being filtered out (source: 2026-06-08-studio-console-design.md).
- Solo filter: only the soloed track's code enters the stack.

## Evolution (the churn)

| Date | Pillar set | Source |
|---|---|---|
| 2026-05-15 | none — single chat+code input | strudel-ai-companion |
| 2026-05-16 | 6: `foundation, bassline, percussion, melody, atmosphere, fx` | 6pillar-architecture |
| 2026-06-01 | 4: `kick, rumble_bass, groove, synth_fx` | 4-pillar-restructure |
| 2026-06-08 | renamed 4: `drums, bass_percussion, melody, transitions` | studio-console |
| 2026-06-08 | **5: `drums, bass, percussion, melody, transitions`** | bass-percussion-split |

The 6→4 collapse merged `bassline`+`atmosphere`→`rumble_bass` and `melody`+`fx`→`synth_fx` (source: 2026-06-01-4-pillar-restructure-design.md). Studio-console then renamed for a mixing-console metaphor; the split re-separated bass from percussion.

## Related pages

- [[semanticbeats]]
- [[compiler]]
- [[sound-library]]
- [[generation-mode]]

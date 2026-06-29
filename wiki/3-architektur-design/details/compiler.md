# Compiler

**Summary**: `src/compiler.js` deterministically builds each pillar's final Strudel string from state: base pattern → LLM structural mods → per-track knobs → effect transforms. Recompiled from state every time, so there is no string drift. Replaced the older `patchEngine.js` + `operations.js`.

**Sources**: 2026-06-08-studio-console-design.md, 2026-06-12-transformation-mode-design.md, 2026-05-16-semantic-transform-pipeline.md.

**Last updated**: 2026-06-27

---

## Compile chain (per track)

```
pattern.code → wrap in parens → +LLM mods (slow/fast) → +knob layer → +transforms layer → final string
```

`compileTrack(plan, pillarName, pillar)` (source: 2026-06-08-studio-console-design.md):

```js
const pattern = soundLibrary[pillarName].find(p => p.id === plan.selectedId) ?? catalog[0];
let code = `(${pattern.code})`;                       // always parenthesize
if (mods.slowdown > 1) code += `.slow(${mods.slowdown})`;
if (mods.speed && mods.speed !== 1) code += `.fast(${mods.speed})`;  // .fast not .speed (pitch)
const effectiveGain = pillar.muted ? 0 : pillar.knobs.gain;          // mute = gain(0)
code = applyKnobs(code, pillarName, pillar.knobs, effectiveGain);
code = applyTransforms(code, pillar.transforms ?? {});               // added 06-12
```

### Key invariants

- **Always wrap base in `(...)`** before appending modifiers — pattern code may contain inner `stack()`, and bare chaining causes operator-precedence errors in the Strudel runtime.
- **`.fast()` not `.speed()`** for tempo — `.speed()` warps sample pitch.
- **Muted → `.gain(0)`**, not filtered from the stack.
- Missing pattern → returns `''` (safe; `rebuildStack` skips empty).

## Knob layer

Per-pillar knob → effect mapping in `applyKnobs` (source: 2026-06-08-studio-console-design.md). Examples:

| Pillar | Knobs → effects |
|---|---|
| `drums` | gain, drive→`distort`, decay |
| `bass`/bass_percussion | gain, cutoff→`lpf`, stutter→`degradeBy` |
| `melody` | gain, cutoff→`lpf`, resonance→`lpq`, space→`room`+`delay` |
| `transitions` | gain, hpf, size→`room`/`size` |

Knobs recompile **without** re-calling the LLM, using the persisted `selectedId` + `lastMods` on the pillar. See [[pillar-architecture]].

## Transforms layer (TRX)

`applyTransforms` appends effects from `pillar.transforms` in a fixed, musically-correct signal-chain order (source: 2026-06-12-transformation-mode-design.md):

```
1. Structural/rhythmic: speed_up, slow_down, iter, ply, reverse, palindrome, jux_rev, press
2. Timbre/distortion:   crush, shape, distort, vowel
3. Filters & drops:     lopass, lopass_q, hipass, degrade
4. Spatial (last):      reverb, room_size, echo
```

Rationale: structural mutations affect the timing grid → distortion runs on raw signal → filters shape spectrum → reverb/delay process the already-shaped signal. See [[transformation-mode]].

## What it replaced

`patchEngine.js` + `operations.js` were **deleted** in the studio-console refactor (source: 2026-06-08-studio-console-design.md).

The deleted lineage (sources: 2026-05-16-semantic-transform-pipeline.md, 2026-05-16-style-library-layer.md): `operations.js` held a closed `ALLOWED_OPERATIONS` vocabulary (`increase_reverb`, `decrease_cutoff`, `add_delay`, …) with regex handlers that adjusted-or-appended `.method(N)` calls; `patchEngine.applyTransformation` reduced an operations array onto code; `styles.js` `expandStyle` scaled a style+target+intensity into those operations. This whole string-mutation approach was superseded by the state-recompile model.

## Related pages

- [[sound-library]]
- [[pillar-architecture]]
- [[transformation-mode]]
- [[generation-mode]]

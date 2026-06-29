# Strudel Engine

**Summary**: Strudel is the browser live-coding music engine that actually produces sound. SemanticBeats wraps it in `src/strudel.js` — init, play (hot-patch), stop — and feeds it a single combined code string built from all pillars.

**Sources**: 2026-05-15-strudel-ai-companion-design.md, 2026-05-19-synthesis-refactor-design.md, 2026-06-01-authentic-samples-design.md.

**Last updated**: 2026-06-27

---

## What Strudel is

Strudel uses mini-notation inside JS functions. Core vocabulary the project relies on (source: 2026-05-15-strudel-ai-companion-design.md):

- **Sounds:** `s("bd sd hh cp")` (drums), `note("c3 e3 g3")`, `n("0 2 4").s("piano")`
- **Mini-notation:** `"bd*4"` repeat, `"[bd sd]*2"` group, `"bd ~ sd"` rest, `"<bd sd>"` alternate per cycle, `"bd(3,8)"` euclidean
- **Combining:** `stack(a,b,c)` simultaneous, `cat(a,b)` sequential
- **Effects (dot chain):** `.room` reverb, `.gain`, `.pan`, `.lpf`/`.hpf` filters, `.speed`, `.slow`/`.fast`, `.delay`, `.crush`, `.shape`, `.distort`

## Wrapper: `src/strudel.js`

Exports `init`, `play`, `stop` (and later `setcpm`). Built on `@strudel/web` (`initStrudel`, `samples`, `evaluate`, `hush`).

- **Hot-patch:** `play(code)` calls `evaluate(code, true)` so the loop updates live without restarting (source: 2026-05-19-synthesis-refactor-design.md).
- **Tempo bypass:** `setcpm(value)` is re-exported and called directly on tempo-slider change — never triggers a full stack rebuild (source: 2026-05-19-synthesis-refactor-design.md). Raw BPM/CPM goes to `setcpm()`, never `setcps()` (which needs ÷60).
- **Error → revert:** if `evaluate` throws, code reverts to last working string; `autoFixCode` gets one retry. See [[llm-pipeline]].

## Sound source: synthesis → samples

The project flipped its sound source midway:

- **Synthesis era** (source: 2026-05-19-synthesis-refactor-design.md): 100% oscillator-based, sample-free. Drums = `note(...).s("sine"/"white"/"square").penv(...).decay(...).sustain(0)`. Deterministic, no asset loading.
- **Authentic samples** (source: 2026-06-01-authentic-samples-design.md): replaced oscillators with hardware drum-machine + instrument samples, prebaked on init:

```js
await initStrudel({
  prebake: () => Promise.all([
    samples('https://raw.githubusercontent.com/felixroos/dough-samples/main/tidal-drum-machines.json'),
    samples('github:tidalcycles/dirt-samples')
  ])
});
```

- `tidal-drum-machines`: TR-808/909 etc., selected via `.bank("RolandTR909")`. Tokens `bd sd hh oh cp`. **Gotcha:** machine goes in `.bank()`, not in `s()` — `s("RolandTR909:0")` returns silence.
- `dirt-samples`: pitched instruments (`moog`, `bass`, `juno`, `fm`, `arpy`, `pad`) used as plain `s()` names.

## Validation before play

`src/validate.js` `validateCode(code)` guards every string before `play()`: rejects empty, markdown fences, unbalanced parens, and any method not in `ALLOWED_STRUDEL_FUNCTIONS` (source: 2026-05-16-semantic-transform-pipeline.md).

## Related pages

- [[compiler]]
- [[sound-library]]
- [[llm-pipeline]]

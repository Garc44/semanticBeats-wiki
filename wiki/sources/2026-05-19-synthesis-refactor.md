# Source: Synthesis Refactor (2026-05-19)

**Summary**: Completed the shift to 100% self-contained oscillator synthesis (sample-free), expanded the synthesis-native operation vocabulary, hot-patched tempo without string rebuild, and scaled intensity to spatial depth (reverb).

**Sources**: raw/2026-05-19-synthesis-refactor-design.md, raw/2026-05-19-synthesis-refactor.md.

**Last updated**: 2026-06-27

---

## What it specced

- `soundLibrary.js` — `SYNTH_DRUMS` map (sample name → oscillator chain, e.g. `"bd:0": note("b0").s("sine").penv("3 0").decay(0.09).sustain(0)`); all `foundation`/`percussion` strings rewritten; multi-voice comma patterns → inline `stack()`.
- `operations.js` — 3 new handlers `change_waveform`, `adjust_decay`, `adjust_lpq` (regex-safe against `s("white")`/sample tokens).
- `styles.js` — new ops wired into `acid`/`ambient`/`dub`/`breakcore`.
- `strudel.js` — re-export `setcpm`; tempo slider calls it directly, bypassing `rebuildStack`. Play hot-patches via `evaluate(code, true)`.
- `pillars.js` — master chain appends `.room(intensity * 0.4)`.

## Status

The synthesis sound source was **reversed** ~2 weeks later by the move to authentic samples (source: 2026-06-01-authentic-samples-design.md, see [[2026-06-01-authentic-samples]]). The tempo hot-patch / `setcpm` mechanism survives. See [[strudel-engine]].

## Related pages

- [[strudel-engine]]
- [[sound-library]]
- [[2026-06-01-authentic-samples]]

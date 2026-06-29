# Source: Authentic Samples Migration (2026-06-01)

**Summary**: Replaced all synthesized oscillator patterns with authentic hardware drum-machine samples (tidal-drum-machines: TR-808/909) and vintage instrument samples (dirt-samples). Prebake both packs on init. Code structure unchanged — only `s()` tokens change.

**Sources**: raw/2026-06-01-authentic-samples-design.md, raw/2026-06-01-authentic-samples.md.

**Last updated**: 2026-06-27

---

## What it specced

- `strudel.js` — `initStrudel({ prebake: () => Promise.all([samples(tidal-drum-machines), samples('github:tidalcycles/dirt-samples')]) })`. `initialized=true` only on success; rethrow on failure.
- Genre→machine map: techno=909/moog/juno, dub_techno=808/bass/pad, hardgroove & schranz=909/bass/fm.
- **Syntax gotcha:** machine selector goes in `.bank("RolandTR909")`, NOT `s("RolandTR909:0")` (latter = silence). dirt-samples use plain folder names in `s()`.
- Pillar rules: drums drop `note()`+`penv()`; pitched layers keep `note()`, just swap synth name to sample name.
- Verification manual only (pattern strings are data, not logic).

## Status

Current sound source. Reverses the synthesis era (source: 2026-05-19-synthesis-refactor-design.md). Detail in [[strudel-engine]] and [[sound-library]].

## Related pages

- [[strudel-engine]]
- [[sound-library]]
- [[2026-05-19-synthesis-refactor]]

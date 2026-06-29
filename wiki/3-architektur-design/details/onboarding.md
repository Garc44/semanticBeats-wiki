# Onboarding

**Summary**: First-run flow that teaches the three core moves, then gets out of the way. A welcome card ("SEMANTIC BEATS") leads into a four-step spotlight tour over the real UI. Shows once (localStorage flag); replayable via a header `?` button.

**Sources**: 2026-06-22-onboarding-design.md.

**Last updated**: 2026-06-27

---

## Problem

New users land on five empty pillar columns with no sound and no obvious first move, killing the first-30-seconds experience (source: 2026-06-22-onboarding-design.md).

## Module: `src/onboarding.js`

Vanilla JS, no new dependency (the bundle is already ~800 kB; a tour library is unjustified). Exports:

- `shouldShowOnboarding(storage)` — pure; `true` when `storage.getItem('sb_onboarded')` is falsy. Takes a localStorage-like object so it is unit-testable without the DOM.
- `startOnboarding()` — renders welcome card + tour; always runs (used for replay).
- `maybeStartOnboarding()` — runs `startOnboarding()` only if the flag is unset; called once at boot after pillars render.

Marking complete: `localStorage.setItem('sb_onboarded', '1')` on finish or skip.

## Welcome card

Centered modal: Bebas heading "SEMANTIC BEATS", one line on what the app is, the three core moves (1. pick a layer's sound · 2. tweak by feel or words · 3. play), and `TAKE THE TOUR` / `SKIP` buttons. See [[semanticbeats]].

## Spotlight tour

Four ordered steps `{ selector, title, body, placement }`:

1. first `.pillar-card` — "Each column is one layer of your track."
2. `.pillar-prompt` — "Describe a sound or a change here."
3. `.btn-mode` — "GEN makes new sounds · TRX tweaks the feel with one-tap chips."
4. `#play-btn` — "Hit play to hear it all together."

Rendering uses the **box-shadow hole trick**: a large dark box-shadow spread around the target dims everything else while the target stays lit. Themed tooltip card with `01 / 04` counter and BACK/NEXT/SKIP (final = DONE). Reposition on resize; `ESC` skips.

Edge handling: missing target → skip step; no targets → end gracefully; `startOnboarding` is idempotent (tears down any open tour first). DOM rendering not unit-tested (matches project convention: Strudel and UI untested).

## Replay

Header `?` button → `startOnboarding()`, bypassing the stored flag.

## Related pages

- [[ui-design]]
- [[semanticbeats]]
- [[generation-mode]]

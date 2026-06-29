# Source: Onboarding Flow (2026-06-22)

**Summary**: First-run onboarding — welcome card ("SEMANTIC BEATS") + four-step spotlight tour over the real UI, teaching the three core moves. Shows once via localStorage flag; replayable via header `?`. Vanilla JS, no dependency.

**Sources**: raw/2026-06-22-onboarding-design.md, raw/2026-06-22-onboarding.md.

**Last updated**: 2026-06-27

---

## What it specced

- `src/onboarding.js` — `shouldShowOnboarding(storage)` (pure, testable), `startOnboarding()`, `maybeStartOnboarding()`. Flag `sb_onboarded`.
- Welcome card: Bebas heading, three core moves, TAKE THE TOUR / SKIP.
- Spotlight tour: 4 steps over `.pillar-card`, `.pillar-prompt`, `.btn-mode`, `#play-btn`; box-shadow "hole" highlight; tooltip with `01/04` counter; ESC = skip; reposition on resize; idempotent teardown.
- Header `?` replay button (bypasses flag).
- Tests: `shouldShowOnboarding` + tour step-list integrity. DOM not unit-tested (project convention).

## Status

Current. Concept in [[onboarding]]. This source confirms the canonical project name "SEMANTIC BEATS". See [[semanticbeats]] and [[ui-design]].

## Related pages

- [[onboarding]]
- [[ui-design]]
- [[semanticbeats]]

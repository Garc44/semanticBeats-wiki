# UI Design

**Summary**: The interface is a horizontal row of per-pillar cards (code display + chips + chat + knobs + mute/solo), styled in a brutalist underground-rave-poster theme: pure black, single coral-red accent, Bebas Neue condensed type, sharp corners, grain overlay.

**Sources**: 2026-05-16-6pillar-architecture-design.md, 2026-06-08-berghain-reskin-design.md, 2026-06-08-studio-console-design.md.

**Last updated**: 2026-06-27

---

## Layout

Header (logo · status · play/stop · `?` replay) over a horizontal scrollable row of pillar cards. Each card (source: 2026-06-08-studio-console-design.md):

```
[ pillar icon · name · M · S · GEN/TRX toggle ]
[ compiled code display (contenteditable) ]
[ per-track knob sliders ]
[ chat area ]
[ chip row — GEN sound chips / TRX emotion chips ]
[ free-text prompt input · → ]
```

Knob sliders are defined per pillar in `TRACK_KNOBS` (`ui.js`). **Critical render rule:** sliders read live `pillar.knobs[key] ?? default`, never the default alone — `renderPillar` runs on every re-render (mute/solo/apply), and reading defaults would reset user-adjusted knobs (source: 2026-06-08-studio-console-design.md).

The earlier 6-pillar layout had a global sliders row (tempo/volume/filter/intensity) between header and pillars (source: 2026-05-16-6pillar-architecture-design.md).

## Berghain / underground theme

Pure-CSS reskin, no layout or JS change (source: 2026-06-08-berghain-reskin-design.md).

| Token | Value | Use |
|---|---|---|
| `--bg` | `#000000` | page |
| `--surface` | `#0a0a0a` | header, controls |
| `--accent` | `#E8302A` | coral-red — borders, buttons, focus, active states |
| `--text` | `#f0f0f0` | body/code |
| `--muted` | `#555555` | labels, placeholders |

- **Type:** Bebas Neue (Google Fonts) for logo/pillar names/buttons/labels — uppercase, wide letter-spacing. Courier mono for code; Segoe UI for chat body.
- **Corners:** `border-radius: 0` everywhere (sharp).
- **Grain:** CSS-only SVG `fractalNoise` overlay via `body::after`, `opacity: 0.07`, tiled 200×200, `pointer-events:none`, `z-index:9999`.
- Pillar icons: inline SVG, red stroke (drums = circle+dot, bass = sine wave, melody = triangle, transitions = square+cross).

## Motion

Glow (`--glow`/`--glow-soft`) and `msg-in` entrance keyframes, all guarded by `prefers-reduced-motion` (source: 2026-06-22-onboarding-design.md). See [[onboarding]].

## Related pages

- [[pillar-architecture]]
- [[onboarding]]
- [[generation-mode]]
- [[transformation-mode]]

# Source: Berghain / Underground Poster Reskin (2026-06-08)

**Summary**: Pure CSS/visual reskin to an underground rave-poster aesthetic — pure black, single coral-red accent (`#E8302A`), Bebas Neue condensed type, sharp corners, grain overlay. No layout or JS change.

**Sources**: raw/2026-06-08-berghain-reskin-design.md, raw/2026-06-08-berghain-reskin.md.

**Last updated**: 2026-06-27

---

## What it specced

- Color tokens: `--bg #000`, `--surface #0a0a0a`, `--border #1a1a1a`, `--accent #E8302A`, `--text #f0f0f0`, `--muted #555`.
- Bebas Neue (Google Fonts) for logo/pillar names/buttons/labels (uppercase, wide tracking); Courier mono for code; Segoe UI for chat.
- `border-radius: 0` on all interactive elements.
- Grain: CSS-only SVG `fractalNoise` overlay via `body::after`, opacity 0.07.
- Per-pillar inline SVG icons (red stroke).
- Files: `style.css` + Google Fonts `<link>` in `index.html`. No JS, no layout change.

## Status

Current theme. Full detail in [[ui-design]].

## Related pages

- [[ui-design]]
- [[onboarding]]

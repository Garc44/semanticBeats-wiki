# Source: 4-Pillar Restructure (2026-06-01)

**Summary**: Collapsed the 6 pillars into 4 cleaner ones (`kick, rumble_bass, groove, synth_fx`). Two are renames; two are new merged catalogs with baked `stack()` patterns. Deleted `styles.js` as dead code.

**Sources**: raw/2026-06-01-4-pillar-restructure-design.md, raw/2026-06-01-4-pillar-restructure.md.

**Last updated**: 2026-06-27

---

## What it specced

| New | Source | Strategy |
|---|---|---|
| `kick` | `foundation` | rename |
| `rumble_bass` | `bassline`+`atmosphere` | new catalog, baked stacks |
| `groove` | `percussion` | rename |
| `synth_fx` | `melody`+`fx` | new catalog, baked stacks |

- New catalogs bake bass+drone (`rumble_*`) and melody+fx (`synthfx_*`) into single `stack()` patterns.
- `GENRE_PRESETS.techno` maps the 4 pillars to default pattern IDs.
- `styles.js` **DELETED** (never imported — dead since techno refactor).
- UI fix: `pillar.name.replace(/_/g,' ').toUpperCase()`.

## Status

Superseded ~1 week later: studio-console renamed these 4 (source: 2026-06-08-studio-console-design.md), then bass/percussion split made 5. See [[pillar-architecture]].

## Related pages

- [[pillar-architecture]]
- [[2026-06-08-studio-console-refactor]]
- [[sound-library]]

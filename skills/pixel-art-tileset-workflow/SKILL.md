---
name: pixel-art-tileset-workflow
description: Create pixel art tilesets with autotile variants, palettes, and clean in-game readability.
---

# Pixel Art Tileset Workflow

Create pixel art tilesets with autotile variants, palettes, and clean in-game readability.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Tiles look noisy or repeat obviously
- Edges between terrains are messy
- Sprites clash with background tiles

## Workflow
1. **Palette first** — Limited ramp per material, shared light direction, and background colors less saturated than sprites.
   Verify this step in a playable build or simulation before moving on.
2. **Tile size discipline** — Design at final resolution; clusters of pixels, no single stray pixels.
   Verify this step in a playable build or simulation before moving on.
3. **Autotile set completeness** — Inner/outer corners, edges, and isolated tiles for every terrain pair.
   Verify this step in a playable build or simulation before moving on.
4. **Variation tiles** — Two to four variants per common tile, scattered to break repetition.
   Verify this step in a playable build or simulation before moving on.
5. **Readability pass** — Squint test at game zoom; walkable, blocked, and hazard tiles distinguishable instantly.
   Verify this step in a playable build or simulation before moving on.
6. **Animation frames** — Water, lava, and grass sway on shared frame counts for easy syncing.
   Verify this step in a playable build or simulation before moving on.
7. **Export cleanly** — Power-of-two atlas, padding to prevent bleeding, nearest-neighbor filtering in engine.
   Verify this step in a playable build or simulation before moving on.
8. **Mockup scene** — Assemble a sample level from the set before producing the full tileset.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Terrain transitions have all corner cases
- [ ] Walkable versus blocked reads instantly
- [ ] No texture bleeding at game zoom
- [ ] Sample level approved before full production

## Pitfalls
- Detail noise at small tile sizes
- Background as saturated as characters
- Missing inner-corner autotiles
- Bilinear filtering blurring pixel art

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

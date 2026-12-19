---
name: split-screen-camera-layout-design
description: Design split-screen layouts, viewports, and HUD scaling for local multiplayer on one display.
---

# Split-Screen Camera Layout Design

Design split-screen layouts, viewports, and HUD scaling for local multiplayer on one display.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Split-screen views are too small to read or aim.
- HUD elements overlap or shrink illegibly.
- Players lose track of which viewport is theirs.

## Inputs to gather

- Player count: 2, 3, or 4
- Display sizes and viewing distance
- Shared vs. per-player HUD information

## Workflow

1. **Choose split geometry.** Vertical split for wide FOV racing, horizontal for platformers; dynamic split when players separate.
2. **Scale FOV per viewport.** Adjust field of view so split views do not feel zoomed or distorted.
3. **Duplicate HUD minimally.** Health/ammo per viewport; shared objectives once, centered.
4. **Color-code players.** Viewport borders, markers, and nameplates match player colors consistently.
5. **Handle joining/leaving.** Viewports resize smoothly when players drop in or out.
6. **Budget rendering cost.** Split-screen multiplies draw calls; reduce effects per viewport if needed.
7. **Test readability at distance.** Smallest text readable from couch distance on a modest TV.

## Quality checks

- [ ] Each player instantly identifies their viewport.
- [ ] Aiming and reading HUD works in the smallest split.
- [ ] Frame rate holds with all viewports active.
- [ ] Join/leave transitions do not disorient players.

## Pitfalls

- Four-player split with full single-player HUD in each quadrant.
- FOV unchanged making split views feel like binoculars.
- Shared minimap markers confusing whose objective is whose.
- Testing only on a large monitor up close.

**Deliverable:** A viewport layout spec with HUD scaling and player identification rules.

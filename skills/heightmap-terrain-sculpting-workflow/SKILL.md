---
name: heightmap-terrain-sculpting-workflow
description: Sculpt game terrain from heightmaps with erosion, splat painting, and gameplay-driven shaping.
---

# Heightmap Terrain Sculpting Workflow

Sculpt game terrain from heightmaps with erosion, splat painting, and gameplay-driven shaping.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Terrain looks like random noise with no playable spaces.
- Paths, arenas, and sightlines were not planned into the land.
- Texture painting seams and tiling are obvious.

## Inputs to gather

- Map size, height range, and traversal methods
- Gameplay spaces: arenas, paths, settlements
- Biomes and texture sets

## Workflow

1. **Block out gameplay first.** Flatten arenas, carve paths, and place landmarks before detail sculpting.
2. **Start from macro shapes.** Large mountain/valley forms first; detail noise last and subtle.
3. **Apply erosion selectively.** Hydraulic/thermal erosion for realism, masked away from gameplay areas.
4. **Paint splats by rules.** Slope and height based auto-painting, then hand-touch paths and clearings.
5. **Break tiling.** Macro variation textures and decals over repeating detail maps.
6. **Check traversal everywhere.** Slope limits for characters/vehicles; no unreachable-looking playable areas.
7. **Bake and budget.** Heightmap resolution vs. memory; LOD and streaming settings per platform.

## Quality checks

- [ ] Paths and arenas read clearly from gameplay camera.
- [ ] No slope traps or invisible walls on walkable-looking ground.
- [ ] Texture tiling is not obvious at play distance.
- [ ] Terrain collision matches visuals everywhere.

## Pitfalls

- Noise-generated terrain with gameplay forced on top.
- Erosion destroying designed paths and platforms.
- One texture stretched over the whole map.
- Sculpting detail before macro layout is approved.

**Deliverable:** A sculpted terrain with gameplay blockout, splat rules, and traversal checks.

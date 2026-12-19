---
name: roblox-terrain-sculpting-workflow
description: Sculpt playable terrain with materials, water, and performance in mind.
---

# Roblox Terrain Sculpting Workflow

Sculpt playable terrain with materials, water, and performance in mind.

## When to use

Use terrain tools for landscapes, islands, caves, and race tracks with natural shapes.

- Islands and coastlines with swimmable water.
- Mountains, valleys, and cave systems.
- Terrain-based obby or racing environments.

## Workflow

1. Block out major shapes with large brushes before detail passes.
2. Paint materials by height and slope for natural transitions.
3. Carve paths and gameplay areas flatter than decorative slopes.
4. Set water level and test swimming, boats, and drowning rules.
5. Add props and vegetation as meshes, budgeted by area.
6. Check character traversal: slopes players can and cannot climb.
7. Use terrain regions or smooth tools to fix jagged artifacts.
8. Save terrain backups before major sculpting sessions.

## Quality checks

- Players can traverse intended routes without getting stuck.
- Materials transition naturally with no checkerboard artifacts.
- Water areas behave consistently at edges.
- Terrain detail does not tank mobile frame rate.

## Pitfalls

- Over-detailed terrain everywhere wastes voxel budget.
- Steep slopes cause sliding and camera clipping.
- Decorating before gameplay routes are proven wastes work.
- Terrain edits are hard to undo precisely; snapshot often.

## Server authority

Terrain is shared world geometry; gameplay triggers on it still resolve server-side.

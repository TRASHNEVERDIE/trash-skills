---
name: godot-tilemap-autotiling
description: Build Godot TileMap/TileMapLayer levels with terrain autotiling, collision, and navigation.
---

# Godot Tilemap Autotiling

Build Godot TileMap/TileMapLayer levels with terrain autotiling, collision, and navigation.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Hand-placing edge tiles takes forever
- Tile collision and navigation disagree
- Levels look grid-locked and repetitive

## Workflow
1. **Terrain sets with peering bits** — Define terrain rules so edges, corners, and transitions autotile correctly.
   Verify this step in a playable build or simulation before moving on.
2. **Layer separation** — Ground, decoration, collision-heavy props, and foreground on separate TileMapLayers.
   Verify this step in a playable build or simulation before moving on.
3. **Physics layers per tile type** — Walls block, water slows or blocks, hazards damage, each on named layers.
   Verify this step in a playable build or simulation before moving on.
4. **Navigation baking** — Bake navmesh from walkable tiles; verify enemies path around obstacles.
   Verify this step in a playable build or simulation before moving on.
5. **Variation tiles** — Random alternative tiles and flipping break repetition in large flat areas.
   Verify this step in a playable build or simulation before moving on.
6. **Custom data layers** — Tag tiles with footstep sound, damage, or fertility for gameplay queries.
   Verify this step in a playable build or simulation before moving on.
7. **Runtime editing** — Set and erase cells for destructible terrain, then update navigation.
   Verify this step in a playable build or simulation before moving on.
8. **Performance** — Chunk large maps, disable processing off-screen, and reuse one TileSet resource.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Painting terrain auto-creates clean edges
- [ ] Collision, navigation, and visuals agree
- [ ] Footstep and hazard data come from tiles
- [ ] Large maps hold frame rate

## Pitfalls
- Autotile rules missing inner corners
- Decoration tiles accidentally blocking movement
- Navigation baked before final layout
- One TileSet copy per level drifting apart

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

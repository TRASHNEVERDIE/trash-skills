---
name: unity-terrain-sculpting-texturing
description: Sculpt and texture Unity Terrain with heightmaps, splat layers, and detail scatter that performs well.
---

# Unity Terrain Sculpting Texturing

Terrain work is equal parts landform readability and texture budget. Players read silhouettes and paths long before they notice detail.

## When to use

- Outdoor level needs hills, paths, and readable landmarks
- Terrain textures look tiled or blurry up close
- Grass and trees are hurting draw calls or memory

## Workflow

1. **Block landforms first**
   Sculpt large masses, valleys, and a clear main path at low resolution; gameplay routes before decorative bumps.

2. **Import heightmaps carefully**
   Use 16-bit RAW or EXR heightmaps scaled to real metres, and check cliff angles against character slope limits.

3. **Paint splat layers by logic**
   Base grass, rock on steep slopes via slope rules, dirt on paths, sand near water; hand-paint only focal areas.

4. **Break tiling visibly**
   Use two scales of the same texture, noise-masked blending, and scattered rocks or decals at path edges.

5. **Scatter details with density maps**
   Grass density follows moisture and distance from paths; set detail distance so it fades before it shimmers.

6. **Bake and test traversal**
   Place trees as terrain trees for instancing, then walk every route checking slope, holes, and falling-through seams.

## Quality checks

- Main route is readable from the spawn point without a minimap
- No obvious texture repeat within a 20 m view
- Frame rate holds at the densest grass viewpoint
- Player cannot climb slopes meant to be walls

## Pitfalls

- Sculpting at maximum resolution before the layout is proven
- One grass texture stretched over a whole biome
- Detail distance so high the GPU draws grass to the horizon
- Terrain holes hidden under props that players fall into

---
name: unreal-landscape-foliage-workflow
description: Sculpt Unreal landscapes and paint foliage with layers, grass types, and performance budgets.
---

# Unreal Landscape Foliage Workflow

Unreal landscape tools reward planning: component size, material layers, and foliage density decide both look and frame rate.

## When to use

- Open-world or large outdoor level needs terrain and vegetation
- Foliage is beautiful in editor but slow in game
- Paths, cliffs, and beaches need distinct materials

## Workflow

1. **Size the landscape sensibly**
   Choose component count and section size for the target platform; huge landscapes with tiny components waste memory.

2. **Sculpt in passes**
   Broad shapes with large brushes, then erosion and noise, then gameplay flattening for bases and roads.

3. **Build a layered material**
   Grass, rock, dirt, and sand layers blended by slope and height in the material, painted manually only for paths.

4. **Use foliage types with rules**
   Set density, slope limits, and scale range per foliage type; trees avoid cliffs and paths via layer masks.

5. **Set cull distances per species**
   Grass culls early, hero trees late; use LODs and impostors beyond a few hundred metres.

6. **Bake navigation and lighting**
   Rebuild navmesh after sculpting and check streaming cells so foliage does not pop at cell borders.

## Quality checks

- Frame rate holds in the densest forest view on target hardware
- No foliage floating above or buried in slopes
- Paths read clearly from gameplay camera height
- Landscape material compiles without texture sample warnings

## Pitfalls

- Painting millions of grass instances with no cull distance
- Sculpting detail before road and base locations are locked
- One landscape material layer per texture with no slope blending
- Forgetting collision on foliage that should block vehicles

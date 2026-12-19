---
name: unreal-lumen-nanite-performance
description: Use Unreal Lumen global illumination and Nanite geometry within a realistic performance budget.
---

# Unreal Lumen Nanite Performance

Lumen and Nanite remove old baking and LOD chores but move cost to the GPU. Knowing their failure modes keeps scenes fast and artifact-free.

## When to use

- Dynamic time-of-day or destructible levels need real-time GI
- High-poly assets cause LOD popping or authoring overhead
- Scene looks great but misses frame budget on target GPU

## Workflow

1. **Decide what truly needs Lumen**
   Interiors with moving lights benefit most; static exteriors may run baked or simpler lighting far cheaper.

2. **Feed Lumen good geometry**
   Use Nanite or simplified distance-field meshes for GI; thin walls leak light without proper thickness.

3. **Enable Nanite selectively**
   Hero rocks and architecture yes; foliage, translucent, and skinned meshes need checking against current limits.

4. **Tune quality scalably**
   Expose Lumen quality, reflection resolution, and Nanite pixel density in scalability settings per platform.

5. **Watch emissive and small lights**
   Many tiny emissive surfaces and point lights stress Lumen; merge or fake with materials where possible.

6. **Profile with stat commands**
   Use GPU visualizer to attribute cost to Lumen, Nanite, shadows, or translucency before cutting art.

## Quality checks

- No obvious light leaks in enclosed rooms
- Frame time stable when camera faces the densest Nanite view
- Lower scalability tier still looks intentional, not broken
- Dynamic objects ground themselves with believable bounce light

## Pitfalls

- Enabling Lumen and Nanite on a mobile target without testing
- Paper-thin walls and floors that leak GI everywhere
- Nanite meshes with no fallback for platforms that lack support
- Chasing artifacts by raising quality instead of fixing geometry

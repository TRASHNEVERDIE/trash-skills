---
name: game-3d-lod-optimization
description: Optimize 3D game scenes with LODs, instancing, occlusion, and texture budgets.
---

# Game 3D LOD Optimization

Optimize 3D game scenes with LODs, instancing, occlusion, and texture budgets.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Frame rate drops in open areas
- Draw calls explode with props
- Pop-in ruins immersion

## Workflow
1. **Profile before optimizing** — GPU time, draw calls, triangle count, and overdraw measured per area.
   Verify this step in a playable build or simulation before moving on.
2. **LOD chains** — Two to four levels per mesh with screen-size thresholds and crossfade or dither transitions.
   Verify this step in a playable build or simulation before moving on.
3. **Instancing for repeats** — Trees, rocks, and props as GPU instances with per-instance variation.
   Verify this step in a playable build or simulation before moving on.
4. **Texture budgets** — Resolution by screen importance, atlases for small props, mipmaps always on.
   Verify this step in a playable build or simulation before moving on.
5. **Occlusion and culling** — Frustum plus occlusion culling, rooms/portals indoors, distance culling for clutter.
   Verify this step in a playable build or simulation before moving on.
6. **Material discipline** — Fewer unique materials, shared shaders, and baked lighting where static.
   Verify this step in a playable build or simulation before moving on.
7. **Streaming** — Load world chunks by distance with hysteresis so borders do not thrash.
   Verify this step in a playable build or simulation before moving on.
8. **Test worst case** — Highest viewpoint, most entities, lowest target hardware, not the average scene.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Worst-case viewpoint holds target frame rate
- [ ] Draw calls within agreed budget
- [ ] LOD transitions are not distracting
- [ ] Memory fits lowest target device

## Pitfalls
- Optimizing without profiling
- Unique material per prop
- LOD pop at close range
- Testing only on a high-end PC

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

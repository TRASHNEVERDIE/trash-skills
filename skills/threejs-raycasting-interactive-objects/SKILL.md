---
name: threejs-raycasting-interactive-objects
description: Build reliable pointer interaction in Three.js with raycasting, hover states, and click-vs-drag discrimination.
---

# Threejs Raycasting Interactive Objects

Raycasting is easy; interaction feel is not. Hover throttling, drag thresholds, and occlusion
handling separate polished viewers from frustrating ones.

## When to use

- Clickable product parts and hotspots
- 3D menus, maps, and configurators
- Games: picking units and objects
- Annotation markers on models

## Workflow

1. Convert pointer to NDC using canvas bounds, not window size, for embedded viewers.
2. Raycast against a curated interactive list, not the whole scene graph.
3. Throttle hover raycasts to animation frame; pointermove can fire faster than render.
4. Distinguish click from orbit-drag by movement threshold and time.
5. Highlight hovered object via emissive/scale/outline; restore previous state exactly.
6. Use instanceId for InstancedMesh and face/uv data for textured picking.
7. Sort intersections by distance; ignore occluded hotspots or fade them.
8. Enlarge invisible hit-proxies for small targets on touch devices.
9. Show pointer cursor only over interactive objects.
10. Sync 3D selection with HTML UI state both ways.

## Quality checks

- Hover responsive without frame drops
- Drag-orbit never triggers clicks
- Occluded items not clickable through walls
- Touch targets comfortably large
- Selection state consistent 3D and UI
- Cursor feedback correct at all times

## Pitfalls

- Raycasting entire scene every pointermove
- Click firing after every orbit drag
- NDC computed from window in an offset embed
- Hover highlight leaking onto previous object
- Tiny meshes unclickable on phones
- Transparent objects blocking picks invisibly

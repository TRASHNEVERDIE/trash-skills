---
name: vr-3d-asset-optimization-quest
description: Optimize 3D assets for standalone VR headsets with triangle, texture, and draw-call budgets.
---

# Vr 3D Asset Optimization Quest

Standalone VR renders stereo at 72-90Hz on mobile GPU: budgets are strict and frame drops cause
discomfort, not just ugliness.

## When to use

- Quest-class VR games and training
- VR product/showroom experiences
- Social VR worlds
- Arch-viz walkthroughs in headset

## Workflow

1. Set budgets: total triangles, draw calls (~100-200), texture memory per scene.
2. LOD chain per asset; impostors/billboards for distant foliage/props.
3. Atlas textures and share materials to cut draw calls; static batching where possible.
4. Texture compression ASTC; sizes by screen importance, mipmaps always.
5. Bake lighting/AO into lightmaps or vertex colors; few dynamic lights/shadows.
6. Simplify shaders: avoid transparency overdraw, expensive per-pixel effects.
7. Use foveated rendering and application spacewarp where platform supports.
8. Profile on device with GPU/CPU frame timing, not desktop estimates.
9. Test worst viewpoint: looking across whole scene, not at a wall.
10. Keep physics colliders simpler than render meshes.

## Quality checks

- Frame rate locked at headset refresh
- Draw calls within budget at worst view
- Textures compressed and mipmapped
- No transparency overdraw hotspots
- Profiled on actual device
- Comfort: no judder in head motion

## Pitfalls

- Desktop asset dropped into VR unchanged
- Dynamic shadows from many lights
- 4K uncompressed textures everywhere
- Transparency layers stacking overdraw
- Profiling only in editor
- Optimizing average view, not worst view

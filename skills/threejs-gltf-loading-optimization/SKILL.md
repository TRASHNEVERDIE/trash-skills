---
name: threejs-gltf-loading-optimization
description: Load and optimize glTF/GLB models in Three.js with Draco/meshopt compression, texture resizing, and loading UX.
---

# Threejs Gltf Loading Optimization

Model weight decides whether a 3D page feels instant or abandoned. Compress geometry and textures,
stream progressively, and show honest progress.

## When to use

- E-commerce 3D product viewers
- Portfolio and marketing hero models
- Web games with many assets
- AR-ready model delivery

## Workflow

1. Audit the GLB: triangle count, texture sizes, material count, animation clips.
2. Compress geometry with Draco or meshopt; wire the matching decoder in GLTFLoader.
3. Resize textures to need (1K-2K), convert to KTX2/Basis for GPU-native compression.
4. Merge static meshes sharing materials; prune unused nodes, cameras, lights from export.
5. Center/scale model to known units at export; normalize in code as a safety net.
6. Use LoadingManager for progress UI; preload critical model, lazy-load the rest.
7. Cache decoded assets; dispose geometries/textures on scene teardown.
8. Set anisotropy from renderer capabilities for ground-grazing textures.
9. Handle load errors with a fallback image/message, never a blank canvas.
10. Test on throttled network and a mid-range phone, not just desktop fiber.

## Quality checks

- Initial load under a few MB for hero model
- Progress UI reflects real bytes/items
- Textures crisp at closest zoom, not beyond
- No decoder errors in console
- Memory released on navigation away
- Fallback shown when load fails

## Pitfalls

- 4K textures on a model shown at 400px
- Draco decoder path wrong: silent hang
- Exporting Blender default cube/lights inside GLB
- Blocking first paint on every asset
- No disposal in SPA: GPU memory leak
- Scale in centimeters treated as meters

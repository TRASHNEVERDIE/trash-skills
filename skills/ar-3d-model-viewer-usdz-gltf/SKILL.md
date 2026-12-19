---
name: ar-3d-model-viewer-usdz-gltf
description: Deliver AR-ready 3D models in glTF and USDZ with correct scale, materials, and web viewer fallback.
---

# Ar 3D Model Viewer Usdz Gltf

AR product viewing fails on details: real-world scale, material fidelity, and format quirks between
Android glTF and iOS USDZ.

## When to use

- E-commerce AR try-in-room
- Web 3D viewers with AR button
- Marketing and packaging AR
- Education interactive models

## Workflow

1. Model at true real-world scale in meters; verify against product dimensions.
2. Author PBR materials in glTF; convert to USDZ and compare side by side.
3. Keep polycount/textures mobile-friendly; compress glTF (Draco/meshopt), textures KTX2 where supported.
4. Set origin at floor contact center for stable AR placement.
5. Embed in model-viewer or platform viewer with poster image and loading state.
6. Provide AR modes: WebXR, Scene Viewer (Android), Quick Look (iOS) fallbacks.
7. Test placement on real floor with varied lighting; check shadow/occlusion behavior.
8. Add hotspots/annotations that do not break AR mode.
9. Fallback gracefully: 3D orbit viewer where AR unsupported, image where WebGL fails.
10. Validate files with glTF validator and USDZ checker before launch.

## Quality checks

- Scale true to product in AR
- Materials match between glTF and USDZ
- Placement stable on floor
- Poster/fallback for unsupported devices
- Load time acceptable on mobile data
- Validators pass without errors

## Pitfalls

- Scale off by 100x: giant/tiny product
- Origin floating above floor
- USDZ conversion losing transparency/emissive
- No fallback: blank box on old phones
- Desktop-weight model for mobile AR
- Testing only in emulator, never real room

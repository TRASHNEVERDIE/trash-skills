---
name: threejs-webgpu-renderer-migration
description: Migrate a Three.js scene from WebGLRenderer to WebGPURenderer with TSL materials and graceful fallback.
---

# Threejs Webgpu Renderer Migration

WebGPU brings compute and modern shading, but migration is a compatibility project: feature-detect,
port materials to node/TSL, and keep WebGL fallback.

## When to use

- Scenes needing compute particles or heavy instancing
- Future-proofing a long-lived 3D product
- Performance-critical visualizations
- Teams adopting TSL node materials

## Workflow

1. Feature-detect navigator.gpu and adapter; fall back to WebGLRenderer silently.
2. Switch imports to three/webgpu build; renderer init is async, await before first frame.
3. Port custom ShaderMaterials to TSL node materials; GLSL strings do not carry over.
4. Check post-processing: use node-based passes compatible with WebGPU backend.
5. Verify texture formats and render-target types supported on target devices.
6. Benchmark both backends on same scene; WebGPU is not automatically faster.
7. Watch for changed defaults: output color space, tone mapping, light intensity units.
8. Test on Chrome/Edge first, then Safari/Firefox support matrix for your audience.
9. Keep a query-param switch to force backend for debugging reports.
10. Log backend chosen in analytics to know real-world coverage.

## Quality checks

- Fallback renders identical scene on WebGL
- No GLSL materials left unported
- Frame time measured on both backends
- Color/exposure match between backends
- Async init handled without blank flash
- Support matrix documented for stakeholders

## Pitfalls

- Assuming WebGPU everywhere in 2025-era browsers
- Custom shaders silently failing to compile
- Forgetting await on renderer initialization
- Post passes from WebGL examples copied blindly
- Shipping without fallback for older devices
- Benchmarking only on a high-end desktop GPU

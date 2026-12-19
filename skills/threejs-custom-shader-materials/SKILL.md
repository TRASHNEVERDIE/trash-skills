---
name: threejs-custom-shader-materials
description: Write custom GLSL ShaderMaterials in Three.js with uniforms, varying, and lighting integration trade-offs.
---

# Threejs Custom Shader Materials

Custom shaders unlock effects built-in materials cannot: fresnel glows, vertex displacement,
stylized toon bands. Know what you give up: lights, shadows, fog need manual handling.

## When to use

- Stylized/toon shading and outlines
- Dissolve, hologram, force-field effects
- Vertex-animated flags, water, foliage wind
- Data-driven color mapping on meshes

## Workflow

1. Start from RawShaderMaterial only if you need full control; ShaderMaterial injects common uniforms/attributes.
2. Declare uniforms (time, color, texture) and update them in the render loop, not by recreating material.
3. Pass world position/normal via varyings; normalize in fragment shader after interpolation.
4. Implement simple lighting manually (dot(normal, lightDir)) or patch built-in material with onBeforeCompile to keep lights/shadows.
5. Handle fog and tone mapping chunks if the scene uses them, or the object will stand out.
6. Keep precision in mind on mobile: mediump artifacts show in gradients.
7. Test with WebGL2 GLSL3 syntax consistently; do not mix attribute/varying keywords wrongly.
8. Animate via time uniform and vertex displacement for GPU-cheap motion.
9. Provide fallback: if shader fails to compile, log and swap to MeshBasicMaterial.
10. Dispose programs/geometries when the effect unmounts in SPA contexts.

## Quality checks

- Effect reads at intended camera distances
- Uniform updates smooth, no recompiles per frame
- Object integrates with scene fog/lighting or intentionally not
- No precision banding on mobile GPUs
- Compile errors caught with fallback
- Performance cost measured, not assumed

## Pitfalls

- Rewriting all lighting when onBeforeCompile would do
- Forgetting normal matrix for non-uniform scale
- Time uniform never updated: frozen effect
- Shader too heavy for fullscreen overdraw
- Mixing GLSL versions causing compile failure
- No disposal: GPU memory grows per route change

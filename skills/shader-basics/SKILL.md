---
name: shader-basics
description: Write beginner shaders for colour, lighting, and effects in Unity, Godot, or GLSL with performance in mind.
---

# Shader Basics

A shader is a small program per vertex and per pixel. Start with colour and UV effects, understand the pipeline stages, and profile before adding expensive math.

## When to use

- Creating custom materials: holograms, dissolves, outlines, water, or toon shading.
- Understanding vertex/fragment stages, UVs, normals, and uniforms.
- Porting simple effects between ShaderLab/HLSL, Godot shading language, and GLSL.
- Fixing shader compile errors and performance problems.

## Workflow

1. **Learn the pipeline** — Vertex shader positions geometry; fragment/pixel shader colours each pixel; varyings pass data between them.
   - Most beginner effects live in the fragment stage.

2. **Start with unlit colour** — Output a uniform colour, then UV gradients, then a texture sample with tiling/offset.
   - Change one thing at a time and compile often.

3. **Use time and UV tricks** — Scroll UVs for water/energy, use sin(time) pulses, and distance from centre for vignettes or rings.
   - Wrap time values to avoid precision loss in long sessions.

4. **Add lighting basics** — Compute diffuse from normal dot light direction; add specular highlights and fresnel rim where useful.
   - Normals must be transformed correctly to world/view space.

5. **Use masks and noise** — Texture masks and noise drive dissolve edges, damage, and blending between materials.
   - Threshold with smoothstep for soft edges.

6. **Expose artist properties** — Uniforms/properties for colour, speed, intensity with sensible ranges and defaults.
   - Artists should not edit shader code to tweak values.

7. **Mind transparency** — Transparent objects sort per-object and cost fill rate; prefer alpha cutout where possible.
   - Overdraw on mobile kills frame rate quietly.

8. **Profile on target hardware** — Check shader variants, texture samples, and instruction count; test the busiest scene on the weakest device.
   - Editor frame rate is not evidence.

## Quality checks

- [ ] Shader compiles without errors or warnings on target platforms.
- [ ] Effect is controllable via exposed properties with good defaults.
- [ ] No sorting artefacts, z-fighting, or precision shimmer in long sessions.
- [ ] Performance holds on the weakest target device in busy scenes.
- [ ] Fallback or simpler variant exists for low-end hardware if needed.

## Pitfalls

- **Copy-paste without understanding**: Random shader code creates unmaintainable materials; learn each line's stage.
- **Branching everywhere**: Dynamic branches per pixel can be costly; use step/smoothstep math.
- **Transparency overuse**: Layered transparent quads cause overdraw and sorting bugs.
- **Ignoring colour space**: Linear vs sRGB mismatches wash out or darken colours.
- **Desktop-only testing**: Shaders fine on PC can melt mobile GPUs; profile early.

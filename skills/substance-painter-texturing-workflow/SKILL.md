---
name: substance-painter-texturing-workflow
description: Texture PBR assets in Substance Painter with layers, masks, generators, and export presets per engine.
---

# Substance Painter Texturing Workflow

Substance Painter rewards layer logic: base material, variation, wear, dirt, each masked
procedurally so revisions are slider changes, not repaints.

## When to use

- Game props and characters
- Product visualization materials
- Arch-viz hero assets
- Stylized hand-painted-look PBR

## Workflow

1. Import mesh with baked maps: normal, AO, curvature, position, thickness from high-poly.
2. Set project texture size and color space; check UV seams under a test material.
3. Build base layers: albedo, roughness variation, metalness where truly metallic.
4. Use generators (edge wear, dirt, rust) driven by curvature/AO, masked and tuned per asset.
5. Hand-paint masks to break procedural uniformity: scuffs where hands touch, dust on top faces.
6. Anchor detail scale to real-world size; noise scale wrong ruins realism fastest.
7. Check material under multiple HDRIs and in target engine lighting.
8. Export with correct preset (Unreal/Unity/glTF): channel packing and sRGB/linear flags.
9. Version the .spp; export textures with naming convention pipeline expects.
10. Optimize: texture size by screen importance, share materials across props.

## Quality checks

- Wear/dirt placed by logic, not uniform noise
- Roughness variation sells material under light
- Seams invisible in final renders
- Export channels correct for engine
- Looks right under several lightings
- Texture size justified by importance

## Pitfalls

- Generators at default: every asset same wear
- Metalness painted on painted/dirty metal
- Noise scale ignoring real-world size
- Bakes with errors texturing over artifacts
- Wrong export preset channel packing
- 4K textures for background props

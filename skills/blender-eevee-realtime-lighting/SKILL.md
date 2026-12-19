---
name: blender-eevee-realtime-lighting
description: Light scenes in Eevee for real-time preview and stylized renders with shadows, AO, and volumetrics balanced.
---

# Blender Eevee Realtime Lighting

Eevee trades physical accuracy for speed: shadow map resolution, AO distance, and bloom settings
decide whether it looks cheap or intentional.

## When to use

- Stylized animation and previs
- Game-asset look development
- Fast client previews of Cycles scenes
- Motion graphics with 3D elements

## Workflow

1. Choose shadow method per light; soft shadows need larger radius and higher cube/ cascade size.
2. Enable ambient occlusion with distance matched to scene scale; too large grays everything.
3. Use light probes / irradiance volumes for indirect bounce in interiors.
4. Bloom threshold set so only emitters and specular hits glow, not white diffuse.
5. Screen-space reflections for glossy floors; set thickness to avoid halo artifacts.
6. Volumetrics: low density plus anisotropy for god rays; watch step count vs banding.
7. Match color management (AgX) between Eevee preview and Cycles final.
8. Limit transparent material sorting issues by separating glass into its own collection.
9. Test on the weakest target GPU; Eevee settings scale poorly if overdone.
10. Bake lighting where static to free real-time budget for characters.

## Quality checks

- Shadows stable, no acne or peter-panning
- AO grounds objects without gray wash
- Bloom localized and tasteful
- Reflections plausible at grazing angles
- Frame rate holds on target hardware
- Look matches intended final renderer

## Pitfalls

- Shadow map too small: blocky, leaking shadows
- AO distance in wrong units for scene scale
- Bloom threshold so low the frame hazes
- Expecting Eevee volumetrics to match Cycles
- Transparent objects sorting incorrectly
- Previewing in Eevee, delivering untested Cycles

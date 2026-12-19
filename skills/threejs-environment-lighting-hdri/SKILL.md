---
name: threejs-environment-lighting-hdri
description: Light Three.js PBR scenes with HDRI environment maps, PMREM, and tone mapping for realistic materials.
---

# Threejs Environment Lighting Hdri

Environment lighting is most of PBR realism: a good HDRI gives metals something to reflect and
grounds diffuse shading. Intensity balance with direct lights is the skill.

## When to use

- Product viewers with metal/glass/plastic
- Architectural and automotive showcases
- Character/asset look development
- Any MeshStandardMaterial scene looking flat

## Workflow

1. Load an .hdr equirectangular map; PMREMGenerator converts it for roughness-aware reflections.
2. Set scene.environment for lighting; scene.background only if the HDRI should be visible.
3. Choose HDRI matching the story: studio softboxes for products, sky for outdoor.
4. Balance environment intensity (scene.environmentIntensity or material envMapIntensity) against key light.
5. Use ACESFilmic tone mapping and sRGB output; tune exposure before touching materials.
6. Blur/low-res background version if visible, to hide HDRI artifacts and save memory.
7. Rotate environment (environmentRotation) to place highlights where composition needs them.
8. Add a directional light with shadows for grounding; env light alone gives no contact shadow.
9. Compress HDRI or use smaller resolution; 1K-2K usually suffices for lighting.
10. Check white materials for color cast from a tinted HDRI.

## Quality checks

- Metals reflect a believable environment
- No color cast on neutral materials
- Contact shadows ground the object
- Exposure balanced, highlights not clipped
- Background choice intentional
- Load weight reasonable for the page

## Pitfalls

- scene.background set accidentally: stretched HDRI backdrop
- Environment intensity maxed: flat, shadowless look
- 8K HDRI for lighting only, huge download
- Tone mapping off: clipped, video-game colors
- No direct light: floating product look
- Studio HDRI on an outdoor scene story

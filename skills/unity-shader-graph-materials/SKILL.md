---
name: unity-shader-graph-materials
description: Author URP materials in Unity Shader Graph for stylized surfaces, dissolves, outlines, and animated effects.
---

# Unity Shader Graph Materials

Author URP materials in Unity Shader Graph for stylized surfaces, dissolves, outlines, and animated effects.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- You need a custom look (toon, hologram, dissolve) without writing HLSL.
- Effects like damage flash or shield fresnel must be art-directable.
- Materials must stay cheap on low-end devices.

## Inputs to gather

- Reference images for the target look
- Which parameters artists will tweak per material
- Performance limits: texture samples, transparency, overdraw

## Workflow

1. **Start from the right master.** Lit for surfaces, Unlit for effects/UI; choose opaque vs. transparent deliberately.
2. **Expose named properties.** Color, texture, dissolve threshold as properties so material instances can vary.
3. **Build reusable sub-graphs.** Fresnel, triplanar, or wind sway as sub-graphs shared across materials.
4. **Animate with time carefully.** Use Time node with speed property; pause-friendly effects should use a custom time input.
5. **Watch precision and cost.** Use half precision on mobile, limit texture samples, avoid discard-heavy effects on big screens.
6. **Add keyword variants sparingly.** Each shader feature multiplies variants; prefer properties over keywords.
7. **Preview in scene lighting.** Check the material under baked and realtime light, not only the graph preview.

## Quality checks

- [ ] Material instances vary look without duplicating the graph.
- [ ] No pink materials on any target platform or pipeline asset.
- [ ] Transparent effects sort correctly against particles and water.
- [ ] Shader compiles without variant explosion warnings.

## Pitfalls

- Building one mega-graph for every surface in the game.
- Using transparency for effects that could be opaque with alpha clip.
- Forgetting SRP Batcher compatibility when adding custom code.
- Tuning colors in isolation, then clashing with level lighting.

**Deliverable:** A small library of Shader Graph materials with exposed, documented properties.

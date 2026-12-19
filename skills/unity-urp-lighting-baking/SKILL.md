---
name: unity-urp-lighting-baking
description: Plan Unity URP lighting with baked lightmaps, light probes, reflection probes, and realtime shadows within a frame budget.
---

# Unity URP Lighting and Baking

Plan Unity URP lighting with baked lightmaps, light probes, reflection probes, and realtime shadows within a frame budget.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Scenes look flat or blow out, and realtime lights cost too much on mobile.
- Static environments should carry baked detail while characters stay dynamic.
- You need consistent lighting across levels and times of day.

## Inputs to gather

- Static vs. dynamic object list
- Target platform GPU budget and shadow resolution
- Art direction references for mood and contrast

## Workflow

1. **Decide baked vs. realtime.** Static geometry and ambient light bake; one directional light with shadows stays realtime if time changes.
2. **Set lightmap UVs.** Generate lightmap UVs on import for static meshes; fix overlapping UV warnings before baking.
3. **Place light probes deliberately.** Probe groups cover gameplay paths and vertical space so dynamic objects shade correctly.
4. **Add reflection probes.** Box-projected probes per room/area; bake them after final materials.
5. **Tune shadow cascades.** Set shadow distance to gameplay relevance, not the whole map, and fade at the edge.
6. **Use light layers sparingly.** Isolate hero lights to specific layers instead of adding more global lights.
7. **Compare bake quality vs. time.** Start with low samples for iteration, final bake at production settings overnight.

## Quality checks

- [ ] Dynamic characters match the baked environment brightness.
- [ ] No light leaks through walls or seams between lightmap charts.
- [ ] Shadow acne and peter-panning are tuned out at gameplay distance.
- [ ] Frame time on target device holds with worst-case lights visible.

## Pitfalls

- Baking before level geometry is locked, then rebaking daily.
- Realtime point lights everywhere on a mobile target.
- Missing light probes making characters glow or go black indoors.
- Cranking lightmap resolution instead of fixing UV layout.

**Deliverable:** A lighting setup sheet per scene with bake settings and probe placement.

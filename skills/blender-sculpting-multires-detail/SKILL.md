---
name: blender-sculpting-multires-detail
description: Sculpt primary, secondary, and tertiary detail across Multiresolution levels without destroying lower-level forms.
---

# Blender Sculpting Multires Detail

Multires sculpting is a hierarchy: big forms low, pores high. Working level by level keeps the
sculpt editable and the mesh animatable.

## When to use

- Character and creature sculpting for film or games
- Props needing displacement or normal bakes
- Iterating proportions after detail work begins
- Hero assets seen in extreme close-up

## Workflow

1. Start from clean quad topology; fix poles and density before adding Multires.
2. Sculpt primary forms at level 0-1 with Clay Strips and Grab before subdividing.
3. Add levels gradually; each quadruples faces, stop when strokes stop gaining fidelity.
4. Secondary forms at mid levels: muscles, wrinkles, folds with Crease, Pinch, Inflate.
5. Tertiary detail at top level via alphas/stencils at low strength: pores, scales, scratches.
6. Use shape keys sparingly for expression variants on top of the base sculpt.
7. Mask and hide areas for performance; Dyntopo is for concepting, not production multires.
8. Drop to level 1 regularly; detail cannot rescue a weak silhouette.
9. Bake displacement/normal maps from top level to level-0 for render or games.
10. Save incremental versions before each major subdivision step.

## Quality checks

- Silhouette strong with detail hidden
- Detail scale hierarchy: pores < wrinkles < forms
- No faceting at render subdivision
- Baked maps match sculpt without seams
- Viewport performance still workable
- Asymmetry present but not accidental

## Pitfalls

- Subdividing to millions before fixing proportions
- Fine detail erased by later smoothing at low levels
- Dyntopo on a mesh needing clean UVs
- Alpha stamps at full strength look like stickers
- Never checking sculpt under final lighting
- Symmetry left on for the final pass, uncanny result

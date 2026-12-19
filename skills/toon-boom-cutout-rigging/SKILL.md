---
name: toon-boom-cutout-rigging
description: Build cutout character rigs in Toon Boom Harmony with pegs, deformers, and master controllers.
---

# Toon Boom Cutout Rigging

Cutout rigging trades drawing every frame for a puppet that must not look like one: deformers, patch
art, and good pivots hide the puppetry.

## When to use

- TV/streaming 2D series production
- Explainer characters with dialogue
- Reusable mascots across episodes
- Hybrid cutout + frame-by-frame shows

## Workflow

1. Break character into parts with extra art under joints; organize in node view hierarchy.
2. Set pivots at anatomical joints; parent pegs torso-to-limb in chain order.
3. Add envelope/curve deformers on arms, legs, torso for bend and squash.
4. Create master controller for head turns, mouth shapes, hand poses via drawing substitutions.
5. Build mouth chart substitutions synced to dialogue phonemes.
6. Use auto-patch / cutter nodes to hide joint seams where parts overlap.
7. Test extreme poses: reach, sit, run cycle, head turn three-quarter.
8. Save rig as template with naming conventions for the team.
9. Animate with peg keyframes plus deformer tweaks; add smear drawings for fast moves.
10. Check line thickness consistency when parts scale.

## Quality checks

- Joints invisible in normal poses
- Head turn and mouth shapes swap cleanly
- Deformers bend without breaking art
- Rig reusable by another animator
- Extreme poses hold up
- Line weight consistent across parts

## Pitfalls

- Pivots placed at part centers, not joints
- No overlap art: gaps at every bend
- Deformer on everything: mushy character
- Substitutions named inconsistently
- Rig only tested in front view
- Scaling parts until lines mismatch

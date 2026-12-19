---
name: after-effects-shape-layer-morphs
description: Morph icons and logos in After Effects with shape-layer paths, trim paths, and vertex matching.
---

# After Effects Shape Layer Morphs

Shape morphs feel magical when vertex counts and order match. Plan path structure first; the
animation is then simple keyframing.

## When to use

- Icon-to-icon transitions in UI videos
- Logo transformations and reveals
- Explainer diagrams evolving between states
- Social stickers and animated emoji

## Workflow

1. Draw both shapes with the same number of vertices; add points to the simpler shape.
2. Match vertex starting point and direction (first vertex marker) on both paths.
3. Keyframe Path property between shapes; ease with graph editor for organic timing.
4. Use trim paths for line-drawing reveals combined with morphs.
5. Group shapes and use repeater/offset paths for decorative echoes.
6. Animate stroke width and fill color alongside path for richer transitions.
7. Add slight overshoot scale/rotation at morph landing for weight.
8. For complex logos, morph sub-shapes separately with staggered timing.
9. Check intermediate frames for self-intersecting paths; adjust vertex correspondence.
10. Render alpha versions for overlay use in edits.

## Quality checks

- Morph intermediate frames clean, no tangles
- Vertex correspondence intentional
- Timing eased, landing has weight
- Stroke/fill transitions harmonious
- Works on transparent background
- Stagger readable, not chaotic

## Pitfalls

- Mismatched vertex counts: unpredictable morph
- First vertices in different corners: shape flips
- Linear timing: mechanical morph
- Morphing whole logo when parts should stagger
- Stroke width popping at keyframes
- Ignoring self-intersection mid-morph

---
name: blender-grease-pencil-2d-animation
description: Animate hand-drawn 2D in Blender Grease Pencil with layers, onion skinning, and modifiers.
---

# Blender Grease Pencil 2D Animation

Grease Pencil drawings live in 3D space: draw frame by frame, reuse with modifiers, composite over
3D scenes for hybrid looks.

## When to use

- 2D shorts, storyboards, animatics
- Hybrid 2D characters over 3D backgrounds
- Hand-drawn effects: smears, impact frames, speed lines
- Explainer and educational animation

## Workflow

1. Set layers like traditional animation: rough, clean, color, shadow, effects.
2. Draw key poses on twos and check timing before inbetweening.
3. Enable onion skinning with before/after colors to judge spacing and arcs.
4. Generate inbetweens with interpolate, then redraw where it looks mechanical.
5. Apply modifiers non-destructively: noise for boiling lines, thickness, mirror.
6. Fill color on its own layer below line art, using material fills.
7. Parent objects to empties/cameras for parallax in 3D space.
8. Use hold frames and offsets to cycle rain or background crowds.
9. Render transparent film when compositing over other footage.
10. Export image sequences for compositing, video with frame numbers for review.

## Quality checks

- Timing reads from roughs alone
- Line boil intentional and consistent
- Fills stay inside lines at joints
- Spacing shows easing, not mechanical steps
- Layers toggle cleanly for review
- Frame range matches the shot length

## Pitfalls

- Animating on ones everywhere burns time
- Fills sharing the line layer make cleanup painful
- Interpolation across big pose changes melts limbs
- Stroke thickness inconsistent between shots
- Empty frames rendered by a wrong range
- Cleanup before timing approval

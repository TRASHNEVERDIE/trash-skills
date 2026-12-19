---
name: rotoscoping-mask-animation
description: Rotoscoping subjects frame by frame with animated masks, feathering, and edge refinement for compositing.
---

# Rotoscoping Mask Animation

Rotoscoping is patience plus edge strategy: mask in sections, keyframe at direction changes, and
feather to match the plate's motion blur.

## When to use

- Subject isolation for background replacement
- Cleanup and paint-out work
- Stylized traced animation looks
- Product cutouts from video

## Workflow

1. Break subject into mask sections: head, torso, limbs; simpler shapes track better.
2. Keyframe masks at extremes and direction changes; interpolate between, refine where it drifts.
3. Use planar tracking (Mocha/AE tracker) to drive mask points where surfaces allow.
4. Feather 1-3px matched to plate sharpness; motion blur needs wider, directional feather.
5. Check edges against contrasting background (magenta/green) to spot chatter.
6. Animate mask expansion slightly for hair/fur, or use refine-edge tools for fine detail.
7. Work in short sections and render-check composites early, not after all frames.
8. Keep mask point count low; many points jitter independently.
9. For stylized roto looks, simplify shapes and posterize intentionally.
10. Deliver alpha matte plus premultiplied version as pipeline requires.

## Quality checks

- Edges stable, no chattering
- Feather matches plate blur
- Hair/fine detail handled acceptably
- Composite check passed early
- Mask sections move coherently
- Matte clean against contrast background

## Pitfalls

- One giant mask for whole body
- Keyframe every frame: jitter
- Feather zero on soft footage: cutout look
- Checking only on final background
- Too many points fighting each other
- Roto before confirming edit/length

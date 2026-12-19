---
name: spine-2d-skeletal-animation
description: Rig and animate 2D characters in Spine with meshes, weights, IK constraints, and game-ready exports.
---

# Spine 2D Skeletal Animation

Spine skeletal animation gives game characters fluid motion from painted parts. Mesh deformation and
constraints sell weight that rigid cutout cannot.

## When to use

- 2D game characters and enemies
- Mobile game UI mascots
- Interactive storybook characters
- Sprite replacement for many actions

## Workflow

1. Slice artwork into parts with overlap at joints; name layers consistently before import.
2. Build bone hierarchy root-hips-spine-head, limbs branching; set inherit rotation/scale deliberately.
3. Convert torso/limbs to meshes and weight vertices so bends curve instead of crease.
4. Add IK constraints for legs/arms and transform constraints for aiming weapons/heads.
5. Author animations: idle, walk, run, jump, attack; key root motion separately from pose.
6. Use graph editor curves for easing; linear keys look robotic.
7. Skin attachments for outfit/weapon swaps sharing one skeleton.
8. Export atlas + JSON/binary; check texture packing and premultiplied alpha settings.
9. Test in engine runtime: draw order, slot attachments, event keys for footsteps/hits.
10. Keep setup pose clean; every animation returns to it without residue.

## Quality checks

- Joints bend smoothly, no paper creases
- Feet plant without sliding in cycles
- Skins swap without rig changes
- Events fire at contact frames
- Atlas size reasonable for platform
- Animations blend cleanly in engine

## Pitfalls

- Artwork sliced without joint overlap: gaps when bending
- Weights all-or-nothing causing candy-wrapper limbs
- Root motion baked into pose keys
- Linear interpolation everywhere
- Draw order broken when character flips
- Exporting huge atlases for tiny sprites

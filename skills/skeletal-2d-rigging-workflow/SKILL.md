---
name: skeletal-2d-rigging-workflow
description: Rig 2D characters with bones, IK, and mesh deformation in tools like Spine, DragonBones, or Unity 2D Animation.
---

# Skeletal 2D Rigging Workflow

Rig 2D characters with bones, IK, and mesh deformation in tools like Spine, DragonBones, or Unity 2D Animation.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Frame-by-frame animation is too slow for many actions.
- Cutout characters look like paper dolls with stiff joints.
- One character needs many skins/outfits efficiently.

## Inputs to gather

- Character proportions and joint placement
- Animation list: idle, run, attack, hurt
- Runtime: Spine, Unity, Godot, or web

## Workflow

1. **Draw in parts with overlap.** Limbs and torso painted with extra material under joints to avoid gaps when rotating.
2. **Place bones at true pivots.** Shoulder, elbow, hip, knee pivots match anatomy; test extreme poses early.
3. **Weight meshes carefully.** Mesh deformation around joints prevents candy-wrapper twisting.
4. **Add IK for legs/arms.** Two-bone IK for feet planting and aiming; FK for expressive upper body.
5. **Build skins/attachments.** Outfits and weapons as slot attachments swapped at runtime.
6. **Animate with graph editor.** Curves for anticipation and overshoot; avoid linear keys everywhere.
7. **Export and test in engine.** Check draw order, blending, and performance with many characters on screen.

## Quality checks

- [ ] Joints bend without gaps or texture stretching artifacts.
- [ ] Feet plant without sliding in locomotion cycles.
- [ ] Outfit swaps need no re-rigging.
- [ ] Animation file sizes and runtime cost fit the platform.

## Pitfalls

- Cutting parts exactly at joints with no overlap.
- Bones placed by eye without pose tests.
- Too many bones for the runtime budget.
- Animating before the rig is finalized, redoing everything.

**Deliverable:** A rigged character with skins, IK setup, and core animation set.

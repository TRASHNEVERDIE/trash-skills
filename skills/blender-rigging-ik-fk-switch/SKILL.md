---
name: blender-rigging-ik-fk-switch
description: Build an IK/FK switchable limb rig with pole targets, stretch, and seamless pose matching.
---

# Blender Rigging Ik Fk Switch

Animators need FK for arcs and IK for planted hands and feet. A good switch snaps between them
without the limb popping.

## When to use

- Character arms and legs for games or film
- Mechanical limbs and robot arms with controls
- Limbs that must swing freely and lock to surfaces
- Rigs handed to other animators

## Workflow

1. Create three chains: FK, IK, and deform (DEF) bones that skin the mesh.
2. Constrain DEF bones to FK and IK with influence driven by a switch property (0=IK, 1=FK).
3. Add IK constraint with a pole target in front of knees, behind elbows.
4. Set pole angle so the limb bends in the correct plane; test through full range.
5. Build controls with custom shapes: circles for FK, boxes for IK targets.
6. Add IK stretch clamped near 1.2x to avoid noodle limbs.
7. Provide snap operators (Python or visual keying) to match FK to IK and back before switching.
8. Lock unused transform channels on controls.
9. Organize bones into DEF/CTRL/MCH collections; hide mechanism bones.
10. Test a walk pose and a hand-plant pose, switching mid-pose for zero pop.

## Quality checks

- Switching produces no pop after snapping
- Pole direction stable, no flipping at full extension
- Stretch clamped, volume loss acceptable
- Controls selectable, deform bones hidden
- Switch property keyframable and labeled
- Rest pose identical across all three chains

## Pitfalls

- Toggling a single IK constraint on/off pops badly
- Pole target parented to the limb causes flipping
- Wrong bone roll makes FK rotations twist
- Unclamped stretch turns limbs to rubber
- No snap tool forces eyeball matching
- Controls keying meaningless channels pollutes curves

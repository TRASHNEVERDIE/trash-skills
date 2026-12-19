---
name: maya-rigging-deformers-skinning
description: Rig and skin characters in Maya with joints, skin weights, and corrective deformers for clean deformation.
---

# Maya Rigging Deformers Skinning

Maya rigging quality shows at shoulders and hips: joint placement, weight painting, and correctives
decide if poses look anatomical or rubbery.

## When to use

- Film/game character rigs
- Creature and quadruped rigs
- Facial rigs with blendshapes
- Props with mechanical rigs

## Workflow

1. Place joints at anatomical pivots; orient consistently (aim axis down bone).
2. Bind skin with max influences matching engine (usually 4); normalize weights.
3. Paint weights smoothly: gradients across joints, hard boundaries only at rigid parts.
4. Use component editor for precise values on problem vertices.
5. Test pose suite: T-pose, arms up/down, elbow/knee bends, spine twist, jaw open.
6. Add corrective blendshapes driven by joint angle (pose-space) for shoulder/hip volume.
7. Delta mush / tension deformers smooth remaining artifacts subtly.
8. Mirror weights across symmetry; verify center vertices split evenly.
9. Lock bind pose and document it; export skin + skeleton cleanly.
10. Keep control rig separate from deform skeleton for engine export.

## Quality checks

- Pose suite deforms without collapsing
- Weights smooth, no stray influences
- Correctives fire at right angles
- Mirror symmetry verified
- Influence count within engine limit
- Bind pose documented and recoverable

## Pitfalls

- Joints placed by eye, not anatomy
- Weights painted only in bind pose
- Correctives sculpted but not driven
- Unnormalized weights causing scaling
- Too many influences for target engine
- Controls exported as deform bones

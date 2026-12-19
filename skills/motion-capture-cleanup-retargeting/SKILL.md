---
name: motion-capture-cleanup-retargeting
description: Clean motion-capture data and retarget it to characters with foot locking and root-motion handling.
---

# Motion Capture Cleanup Retargeting

Mocap cleanup turns noisy marker data into performance: fix occlusions, plant feet, and retarget
proportions without losing the actor's timing.

## When to use

- Game/film character animation
- Sports and dance capture
- Crowd and background motion
- Previs from performance capture

## Workflow

1. Inspect data: marker swaps, occlusions, jitter spikes; fix in capture software first.
2. Solve skeleton with correct segment lengths; calibrate T-pose/range of motion.
3. Filter jitter lightly; over-smoothing kills contacts and weight.
4. Plant feet: IK foot locking during contact, toe roll preserved.
5. Retarget to target proportions; adjust hip height and limb reach compensation.
6. Handle root motion: in-place vs traveling versions per pipeline need.
7. Layer hand/finger and facial data if captured; otherwise keyframe accents.
8. Check contacts against props/ground plane in scene scale.
9. Blend mocap with keyframed poses for starts/stops and loops.
10. Export FBX with consistent naming, frame rate, and up-axis.

## Quality checks

- Feet plant without skating
- No marker-swap pops or jitter
- Retarget proportions compensated
- Root motion matches pipeline need
- Contacts align with props/ground
- Performance timing preserved

## Pitfalls

- Over-filtering into floaty motion
- Retargeting without proportion compensation
- Foot sliding ignored
- Root motion double-applied in engine
- Axis/frame-rate mismatch on export
- Cleaning data that should be re-captured

---
name: unreal-control-rig-animation
description: Animate procedural motion in Unreal with Control Rig for IK, aiming, and secondary motion.
---

# Unreal Control Rig Animation

Control Rig moves IK and procedural animation into a graph animators can edit, instead of burying it in Blueprint math.

## When to use

- Feet slide or float on stairs and slopes
- Character must aim, look at, or reach for objects
- Tails, antennae, or cloth-like parts need secondary motion

## Workflow

1. **Define the rig hierarchy**
   Mirror the skeleton bones you will drive; keep controls named by function, not by bone index.

2. **Solve legs with two-bone IK**
   Foot targets from ground traces in the Anim Blueprint, pelvis offset from the lower foot, knees via pole vectors.

3. **Aim spine and head in layers**
   Distribute look-at rotation across pelvis, spine, neck, and head with clamped angles per bone.

4. **Add secondary motion springs**
   Spring or verlet-style controls for tails and accessories with stiffness and damping tuned per material.

5. **Blend rig over animation**
   Run Control Rig after the base pose with alpha weights so it enhances rather than replaces authored animation.

6. **Debug in the viewport**
   Draw IK targets and foot traces, test on stairs, ramps, and ledges at gameplay speed.

## Quality checks

- Feet plant without sliding at walk and run speeds
- Look-at never twists the neck past believable limits
- Secondary motion settles quickly without oscillation
- Rig cost per character fits the animation budget with a full crowd

## Pitfalls

- IK solving every frame for distant background characters
- Pole vectors flipping knees when legs straighten
- Procedural aim fighting authored reload or melee animations
- No fallback when ground trace misses, snapping feet to origin

---
name: unity-cinemachine-camera-rigs
description: Build Cinemachine virtual camera rigs in Unity for follow, aim, cutscene, and state-driven gameplay cameras.
---

# Unity Cinemachine Camera Rigs

Build Cinemachine virtual camera rigs in Unity for follow, aim, cutscene, and state-driven gameplay cameras.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- A hand-rolled camera script jitters, clips walls, or fights the player.
- Different states (explore, aim, dialogue) need different framing.
- You want smooth blends between gameplay and cutscene cameras.

## Inputs to gather

- Camera states and their framing goals
- Follow/look-at targets and offset rules
- Collision, FOV, and shake requirements

## Workflow

1. **One brain, many virtual cameras.** Put CinemachineBrain on the main camera; create a virtual camera per state.
2. **Set follow and look-at separately.** Body controls position, Aim controls rotation; tune damping per axis.
3. **Use priority and blends.** Raise priority to activate a state camera; set blend curves so transitions feel intentional.
4. **Add collision handling.** Use the Collider extension with a radius that avoids wall clipping without popping.
5. **Frame with composition guides.** Set screen X/Y and dead zones so the character sits where the art direction wants.
6. **Layer impulse shake.** Use Cinemachine Impulse for impacts with per-event amplitude, never shake the transform directly.
7. **Test at low framerate.** Damping behaves differently at 30 vs 120 fps; verify both.

## Quality checks

- [ ] No jitter when following a physics-driven character.
- [ ] Camera never clips inside walls in tight spaces.
- [ ] State transitions blend without snapping or FOV jumps.
- [ ] Shake returns exactly to the pre-shake framing.

## Pitfalls

- Parenting the camera to the player and adding Cinemachine on top.
- Damping so high the camera lags behind fast movement.
- Forgetting to set the brain's update method for physics characters.
- Using one virtual camera with dozens of runtime tweaks instead of states.

**Deliverable:** A state-based virtual camera rig with blends, collision, and impulse profiles.

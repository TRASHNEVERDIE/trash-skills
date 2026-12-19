---
name: godot-animation-tree-blendspaces
description: Drive Godot character animation with AnimationTree state machines, blend spaces, and parameter control from code.
---

# Godot AnimationTree BlendSpaces

Drive Godot character animation with AnimationTree state machines, blend spaces, and parameter control from code.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- AnimationPlayer calls are scattered and transitions pop.
- Locomotion needs smooth blending between idle, walk, and run by direction.
- Upper-body actions must play over movement.

## Inputs to gather

- Animation clip list and loop points
- Locomotion directions and speeds
- Layered actions: aim, attack, hurt, death

## Workflow

1. **Build a state machine root.** States for locomotion, attack, hurt, death with explicit transition conditions.
2. **Use BlendSpace2D for locomotion.** Place idle/walk/run clips by direction and speed; drive with a velocity parameter.
3. **Blend, don't snap.** Set transition crossfade times per edge; test the fastest direction change.
4. **Layer with Blend2/Add2.** Upper-body bone filter for aiming or carrying while legs keep moving.
5. **Drive parameters from one script.** The character controller sets blend positions and conditions; animation never reads input directly.
6. **Sync footstep events.** Method-call tracks or signals at footfalls for audio and dust, matched to blend speed.
7. **Handle one-shots cleanly.** Attack states return via animation-finished conditions, with input buffering in code.

## Quality checks

- [ ] Direction changes blend without foot sliding at normal speeds.
- [ ] Attacking while moving does not freeze the legs unless designed.
- [ ] Death and hurt interrupt any state reliably.
- [ ] Parameters reset correctly on respawn.

## Pitfalls

- Playing clips directly on AnimationPlayer while a tree also runs.
- Blend spaces with missing corner clips causing weird poses.
- Transition conditions that can never become true, soft-locking states.
- Footstep sounds tied to timers instead of animation events.

**Deliverable:** An AnimationTree graph with documented parameters and transition rules.

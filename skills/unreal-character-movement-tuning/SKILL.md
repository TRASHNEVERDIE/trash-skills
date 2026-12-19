---
name: unreal-character-movement-tuning
description: Tune Unreal CharacterMovementComponent for responsive walking, jumping, crouching, and slopes in your own game.
---

# Unreal Character Movement Tuning

Tune Unreal CharacterMovementComponent for responsive walking, jumping, crouching, and slopes in your own game.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Movement feels floaty, sticky, or slides on slopes.
- Jump height and air control do not match level design metrics.
- Crouch, sprint, and swim states conflict.

## Inputs to gather

- Design metrics: run speed, jump height/distance, step height
- Camera perspective and character capsule size
- Networked or single-player movement

## Workflow

1. **Set metrics first.** Derive jump velocity and gravity scale from target height and hang time, not trial and error.
2. **Tune acceleration and friction.** Ground friction and braking deceleration decide stop/start feel; test on slopes.
3. **Configure capsule and step height.** Capsule radius/height plus MaxStepHeight matched to stair and ledge art.
4. **Separate movement modes.** Walking, falling, crouching, swimming speeds and transitions defined per mode.
5. **Add coyote time and jump buffer.** Small forgiveness windows in the character class make platforming feel fair.
6. **Check slope limits.** Walkable floor angle vs. level ramps; test sliding behavior on steep surfaces.
7. **Verify replication if networked.** Movement prediction settings and root motion choices tested with latency simulation.

## Quality checks

- [ ] Character clears designed jumps with margin, not pixel-perfect.
- [ ] Stopping distance feels consistent on flat and sloped ground.
- [ ] Crouch under designed gaps works; standing blocked correctly.
- [ ] No capsule snagging on door frames or stair edges.

## Pitfalls

- Tuning by feel with no metrics, then levels built to wrong scale.
- Gravity scale changed without recalculating jump velocity.
- Root motion animations fighting capsule movement.
- Testing movement only on a flat test map.

**Deliverable:** A movement tuning sheet with metrics and per-mode settings.

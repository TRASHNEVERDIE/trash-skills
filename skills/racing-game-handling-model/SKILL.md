---
name: racing-game-handling-model
description: Design arcade and simcade car handling: grip, drift, braking, and assists.
---

# Racing Game Handling Model

Design arcade and simcade car handling: grip, drift, braking, and assists.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Cars feel like boats or shopping carts
- Drifting is impossible or mandatory
- Assists help beginners without slowing experts

## Workflow
1. **Choose the model** — Arcade (forgiving grip, boost economy), simcade (weight transfer), or sim (tire model); commit.
   Verify this step in a playable build or simulation before moving on.
2. **Core parameters** — Acceleration curve, top speed, brake force, steering lock by speed, and lateral grip.
   Verify this step in a playable build or simulation before moving on.
3. **Drift design** — Handbrake or lift-off initiates slide; counter-steer angle and drift boost reward control.
   Verify this step in a playable build or simulation before moving on.
4. **Surface grip table** — Asphalt, dirt, grass, and wet each scale grip and rolling resistance distinctly.
   Verify this step in a playable build or simulation before moving on.
5. **Assists as layers** — Steering assist, traction control, ABS, and racing line, each toggleable and named.
   Verify this step in a playable build or simulation before moving on.
6. **Camera and FOV** — Speed-sensitive FOV and camera lag sell velocity without motion sickness.
   Verify this step in a playable build or simulation before moving on.
7. **AI drivers** — Rubber-banding limits, racing lines with error, and aggression settings per difficulty.
   Verify this step in a playable build or simulation before moving on.
8. **Track design around handling** — Corner radii and braking zones derived from measured car performance.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Cars turn predictably at all speeds
- [ ] Drifting is a choice with a payoff
- [ ] Assists can be fully disabled
- [ ] AI races fairly without visible cheating

## Pitfalls
- Steering that is binary at high speed
- Grass that stops cars like glue
- Rubber-banding that punishes good driving
- One handling model for every vehicle class

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

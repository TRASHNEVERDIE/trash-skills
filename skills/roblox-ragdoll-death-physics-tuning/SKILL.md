---
name: roblox-ragdoll-death-physics-tuning
description: Tune ragdoll death physics with joint limits, collision groups, and respawn cleanup.
---

# Roblox Ragdoll Death Physics Tuning

Ragdolls sell impact, but floppy limbs and flying corpses break immersion and physics budgets.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Deaths ragdoll instead of breaking apart
- Knockback launches ragdolls
- Corpses persist briefly for effect
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Replace joints with constraints.** BallSocketConstraints with twist and cone limits per joint, tuned per limb.
   Test it with two Studio players so replication gaps show up immediately.
2. **Set collision groups.** Ragdoll limbs collide with world, not with living players or each other excessively.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Inherit momentum.** Apply killing blow impulse so direction of death reads clearly.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Cap solver cost.** Limit simultaneous ragdolls; oldest despawns early in big battles.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Fade and clean up.** After a few seconds fade parts and destroy; never leave physics debris.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Keep respawn independent.** New character spawns on schedule regardless of corpse state.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Limbs bend within human limits, no full rotations.
- Ragdolls settle quickly without jitter or explosions.
- Corpse count never exceeds the performance cap.
- Respawn timing is unaffected by ragdoll behavior.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Leaving limb self-collision on, causing violent jitter.
- Network ownership fights making corpses teleport.
- Ragdolls colliding with living players and pushing them.
- Forgetting cleanup, accumulating physics parts all session.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

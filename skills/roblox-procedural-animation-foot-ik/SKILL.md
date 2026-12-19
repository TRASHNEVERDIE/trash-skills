---
name: roblox-procedural-animation-foot-ik
description: Add procedural foot IK and body leaning so characters ground naturally on uneven terrain.
---

# Roblox Procedural Animation Foot IK

Foot IK is polish players feel more than see: no floating, no sliding on slopes.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Characters walk on stairs, slopes, and rubble
- Idle poses need weight shifting
- First-person body awareness matters
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Raycast below each foot.** Find ground height and normal under the animated foot position each frame.
   Test it with two Studio players so replication gaps show up immediately.
2. **Offset hip height.** Lower the root by the larger foot offset so neither foot floats.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Rotate feet to slope normal.** Align foot orientation partially to ground normal, clamped to sane angles.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Blend by movement state.** Full IK while grounded and slow; fade out during jumps, slides, and ragdoll.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Lean into turns and acceleration.** Tilt torso by lateral acceleration for weight, smoothed heavily.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Keep it client-local.** IK is visual; server movement and hitboxes use the unmodified root.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Feet plant on stairs without floating or clipping.
- Slope walking looks grounded from third person.
- IK fades cleanly during jumps and falls.
- No per-frame allocations in the IK update.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Raycasting with character parts included, hitting own legs.
- Full slope alignment making feet look broken on steep angles.
- Running IK on every distant NPC at full rate.
- Letting IK move the hitbox, desyncing combat.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

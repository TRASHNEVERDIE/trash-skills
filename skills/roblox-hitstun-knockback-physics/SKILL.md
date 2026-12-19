---
name: roblox-hitstun-knockback-physics
description: Tune hitstun, knockback, and launch physics so combat feels weighty and stays server-consistent.
---

# Roblox Hitstun Knockback Physics

Knockback is where feel and physics fight. Decide who owns velocity before tuning numbers.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Melee hits push, launch, or stun targets
- Combos juggle opponents in the air
- Players complain about rubber-banding after hits
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Define impulse by move data.** Each attack lists knockback direction, power, and hitstun duration in one config.
   Test it with two Studio players so replication gaps show up immediately.
2. **Apply velocity server-side.** Server sets AssemblyLinearVelocity or applies impulse; clients predict only visuals.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Manage network ownership.** Temporarily assign ownership carefully or keep it server-side during stun to avoid fights.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Scale by target state.** Airborne targets take more launch; armored targets resist displacement but still take stun.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Cap total velocity.** Clamp resulting speed so stacked hits cannot launch players across the map.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Restore control cleanly.** When hitstun ends, zero residual velocity components the design does not want kept.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Same combo produces the same launch distance every time.
- Stunned players cannot input actions until stun expires.
- Knockback never clips players through arena walls at max power.
- Victim's screen and attacker's screen agree on position after a second.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Applying knockback on the attacker's client to other players.
- Leaving network ownership with the victim during stun, inviting manipulation.
- Stacking impulses with no cap or decay.
- Using BodyVelocity leftovers that fight the character controller.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

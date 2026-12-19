---
name: roblox-projectile-server-rewind-validation
description: Validate projectile hits on the server with position history rewind for fair hit registration.
---

# Roblox Projectile Server Rewind Validation

Fast projectiles plus latency equals disputed hits. Rewind lets the server judge what the shooter saw.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Hitscan or fast projectile weapons in PvP
- Players with higher ping feel hits do not register
- You need anti-cheat plausibility on shots
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Record position history.** Server stores each character's hitbox position every heartbeat for ~1 second.
   Test it with two Studio players so replication gaps show up immediately.
2. **Timestamp each shot.** Client sends fire time; server clamps it to a sane window behind server now.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Rewind targets, not the world.** Test the shot ray against historical hitbox positions, static geometry stays current.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Validate the shooter too.** Check fire rate, ammo, line of sight from the shooter's historical position.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Cap rewind duration.** Beyond ~250 ms, favor the target; unlimited rewind feels unfair to victims.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Log disputed shots.** Record shooter, victim, rewind amount, and result for tuning and abuse review.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- A 150 ms ping player's on-target shots register reliably.
- Shots fired through walls never validate after rewind.
- Fire-rate violations are rejected regardless of hit result.
- Victims rarely die long after reaching cover.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Trusting client-reported hit victims without any server ray test.
- Rewinding so far that cover becomes meaningless.
- Storing history as full CFrames for every limb when torso suffices.
- Forgetting to validate ammo and reload state on the server.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

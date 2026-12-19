---
name: roblox-boss-encounter-phase-scripting
description: Script multi-phase boss encounters with health thresholds, adds, and arena mechanics.
---

# Roblox Boss Encounter Phase Scripting

A boss fight is a timeline with failure states. Script phases as data, not nested ifs.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Boss changes moveset at health thresholds
- Arena hazards activate per phase
- Adds spawn and must die before the boss is vulnerable
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Define phases as data.** Each phase lists entry actions, ability pool, and the health fraction that ends it.
   Test it with two Studio players so replication gaps show up immediately.
2. **Gate transitions server-side.** Server watches health; crossing a threshold fires phase change exactly once.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Script invulnerability windows.** During transitions the boss takes no damage; communicate it with shield visuals.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Schedule mechanics on timers.** Arena hazards run on phase timers, telegraphed at least a second before damage.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Handle wipe and reset.** All players dead resets boss health, adds, and arena state to phase one cleanly.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Scale for party size.** Health and add counts scale with players present at pull, locked for the attempt.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Phase transitions fire once even under burst damage.
- Wiping fully resets the encounter with no leftover adds.
- Telegraphs always precede arena damage.
- Solo and full-party attempts both match intended duration.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Checking health thresholds on the client.
- Spawning adds without a cap when phases overlap.
- Letting players damage the boss during cutscene transitions.
- Forgetting to clear hazard timers on reset, stacking mechanics.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

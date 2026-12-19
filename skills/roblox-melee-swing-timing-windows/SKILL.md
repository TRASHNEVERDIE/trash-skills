---
name: roblox-melee-swing-timing-windows
description: Design melee swing timing with startup, active, and recovery frames validated on the server.
---

# Roblox Melee Swing Timing Windows

Frame data is the contract between animation and damage. Write it down per move.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Swords, fists, or tools deal damage mid-animation
- Players can dodge during startup
- Combos chain only inside cancel windows
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Define frame data per move.** Startup, active, recovery in seconds, stored beside damage and range in config.
   Test it with two Studio players so replication gaps show up immediately.
2. **Open the hitbox only when active.** Server enables hit detection during the active window, checking overlaps each step.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Track already-hit targets.** One swing hits each target once unless the move is explicitly multi-hit.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Allow cancels in windows.** Input during the cancel window queues the next combo step; earlier input is buffered or dropped by design.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Punish whiffs.** Full recovery plays when nothing is hit, creating counterplay.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Sync animation to data.** Animation length equals total frame data; markers align with active start.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Damage never lands before the blade visually swings.
- Dodging during startup reliably avoids the hit.
- One swing cannot hit the same player twice.
- Combo timing feels identical at 30 and 60 fps.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Dealing damage the instant the remote arrives, ignoring startup.
- Using Touched events that fire multiple times per swing.
- Letting the client report who was hit.
- Animations longer than frame data, causing invisible recovery.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

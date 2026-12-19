---
name: roblox-perception-sight-hearing-ai
description: Build NPC perception with view cones, line-of-sight checks, and noise events.
---

# Roblox Perception Sight Hearing Ai

Fair stealth needs perception players can read. Instant omniscience feels like cheating.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Stealth gameplay where players hide from NPCs
- Guards investigate noises and last-seen positions
- Difficulty scales with detection speed
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Check view cone before raycast.** Dot product against facing rejects most targets cheaply before any raycast.
   Test it with two Studio players so replication gaps show up immediately.
2. **Raycast for line of sight.** One ray per candidate per perception tick, filtered to world geometry only.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Accumulate detection meter.** Fill rate scales with distance and crouching; decay when unseen, so brief glimpses warn first.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Emit noise events with radius.** Sprinting, gunshots, and thrown objects broadcast position plus loudness to nearby NPCs.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Remember last known position.** On losing sight, NPC searches the last seen spot before returning to patrol.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Show feedback to the player.** Detection eye icon or sting sound communicates meter state before full alert.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Crouching behind cover never fills the detection meter.
- A sprinting player behind a guard is heard, a crouching one is not.
- Guards investigate noise points, not the player's exact position.
- Detection speed matches the difficulty setting's design values.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Raycasting every player every frame for every NPC.
- Using distance alone, so NPCs see through walls.
- Snapping instantly to full alert with no warning window.
- Running perception on the client and trusting its alert state.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

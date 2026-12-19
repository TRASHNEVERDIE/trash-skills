---
name: roblox-obby-checkpoint-persistence
description: Save obby stage progress with checkpoints that survive rejoins and team play.
---

# Roblox Obby Checkpoint Persistence

Save obby stage progress with checkpoints that survive rejoins and team play.

## When to use

Use this when stage progress is the core progression and losing it kills retention.

- Stage saves across sessions.
- Skip-stage products that must not corrupt progress.
- Leaderboards for fastest full completion.

## Workflow

1. Number stages and place checkpoint pads with stage attributes.
2. On touch, server validates stage order before advancing progress.
3. Save highest stage in the profile; respawn players at their stage.
4. Allow replaying earlier stages without overwriting best progress.
5. Handle skip products by granting the next checkpoint through the same path.
6. Detect impossible stage jumps (teleport abuse) with distance sanity checks.
7. Show stage in leaderstats and a progress bar in the HUD.
8. Reset timers and stage cleanly for speedrun mode.

## Quality checks

- Rejoining returns the player to their furthest stage.
- Touching an old checkpoint never regresses progress.
- Skip purchases advance exactly one stage.
- Stage jumps without passing checkpoints are rejected.

## Pitfalls

- Client-reported stage numbers invite instant completion claims.
- Checkpoint pads triggering repeatedly spam saves; debounce.
- Spawning inside geometry after map edits needs spawn validation.
- Team obbies need per-player, not shared, progress.

## Server authority

Stage advancement is granted by the server after validating the checkpoint touch.

---
name: roblox-racing-lap-timing
description: Implement race checkpoints, lap timing, and anti-shortcut validation.
---

# Roblox Racing Lap Timing

Implement race checkpoints, lap timing, and anti-shortcut validation.

## When to use

Use this for racing games where lap integrity and ghost times matter.

- Circuit races with ordered checkpoints.
- Time trials with personal bests.
- Drift or stunt scoring zones.

## Workflow

1. Place ordered checkpoint gates around the track; require sequential passing.
2. Record server timestamps at start, each checkpoint, and finish.
3. Validate segment times against a minimum possible duration.
4. Detect wrong-way driving and show a warning UI.
5. Handle respawns by returning to the last checkpoint with time penalty.
6. Store best laps per track in the profile; global boards via ordered stores.
7. Sync race start with a countdown all clients see together.
8. Show live position by checkpoint progress plus distance to next gate.

## Quality checks

- Cutting the track cannot produce a valid lap.
- Lap times are consistent across clients and server.
- Respawn never improves a player's position unfairly.
- Best laps persist and display correctly.

## Pitfalls

- Client-reported times are worthless; timestamp on the server.
- Checkpoint gates too small punish legitimate lines.
- Physics exploits like flinging need segment sanity checks.
- Position calculation must handle lapped players.

## Server authority

Checkpoint order and lap times are judged by the server, not the driver's client.

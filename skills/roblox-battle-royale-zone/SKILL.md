---
name: roblox-battle-royale-zone
description: Implement a shrinking zone, loot scatter, and placement rewards for battle royale modes.
---

# Roblox Battle Royale Zone

Implement a shrinking zone, loot scatter, and placement rewards for battle royale modes.

## When to use

Use this for last-player-standing modes in your own game with fair zone pacing.

- Zone phases with warning, shrink, and damage ticks.
- Loot tiers scattered at points of interest.
- Placement-based rewards and stats.

## Workflow

1. Define zone phases: wait time, shrink time, radius, damage per tick.
2. Pick next circle center inside the current one, biased toward play areas.
3. Render the wall client-side; apply damage server-side by distance check.
4. Scatter loot by tier tables at authored spawn points.
5. Track alive count and placement as players are eliminated.
6. Give early eliminations small rewards to soften frustration.
7. Add respawn or redeploy rules only if the mode supports them.
8. Spectate mode for eliminated players with teammate camera priority.

## Quality checks

- Zone damage matches the displayed phase values.
- Players outside the wall take damage regardless of client state.
- Loot distribution creates hot drops and quiet options.
- Match length lands in the target window.

## Pitfalls

- Circle centers over water or cliffs strand players unfairly.
- Zone damage too low lets players camp outside with heals.
- Loot RNG deciding matches frustrates; guarantee baseline gear.
- Spectating must not leak enemy positions to living teammates.

## Server authority

Zone position, damage, and placements are computed on the server for all players.

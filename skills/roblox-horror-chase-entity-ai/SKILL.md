---
name: roblox-horror-chase-entity-ai
description: Create a horror entity that stalks, chases, and loses players believably.
---

# Roblox Horror Chase Entity Ai

Create a horror entity that stalks, chases, and loses players believably.

## When to use

Use this for horror games where one entity drives tension through sound and sight.

- Stalker entities with patrol, investigate, chase states.
- Noise-based detection from sprinting or flashlights.
- Escape mechanics: lockers, breaking line of sight.

## Workflow

1. Build a state machine: dormant, patrol, investigate, chase, search, retreat.
2. Detect players by sight cone plus line-of-sight raycast, and by noise radius.
3. Give players counterplay: crouch quiet, hide spots, stamina limits.
4. Telegraph state changes with audio stingers and music layers.
5. Pathfind to last known position, then search nearby points.
6. Scale entity speed slightly below sprint so escapes feel earned.
7. Add mercy rules: cooldown after a kill, no camping spawn.
8. Playtest for fairness: deaths should feel explainable.

## Quality checks

- Players can break chase by hiding and staying quiet.
- Entity never sees through walls or floors.
- Audio cues reliably signal danger level.
- New players survive long enough to learn the rules.

## Pitfalls

- Perfect tracking feels like cheating and kills tension.
- Instant-kill without warning frustrates; add grab or down states.
- Entity stuck on geometry breaks immersion; add recovery teleports out of sight.
- Too many entities dilute the singular threat.

## Server authority

Entity perception and kills resolve on the server so hiding works consistently for everyone.

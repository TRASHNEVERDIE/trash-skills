---
name: roblox-pathfinding-npc-navigation
description: Move NPCs through your world with PathfindingService, waypoints, and stuck recovery.
---

# Roblox Pathfinding NPC Navigation

Move NPCs through your world with PathfindingService, waypoints, and stuck recovery.

## When to use

Use pathfinding for guards, pets, enemies, or quest givers that must navigate real geometry.

- Enemies chasing players around obstacles.
- Companion pets following through doors and stairs.
- NPCs walking patrol routes between points.

## Workflow

1. Create paths with agent parameters matching NPC size: radius, height, jump ability.
2. Compute paths on the server; move with Humanoid:MoveTo per waypoint.
3. Handle waypoint actions like Jump from the path's waypoint data.
4. Recompute when the target moves far or the path becomes blocked.
5. Detect stuck NPCs by progress checks and teleport or repath as recovery.
6. Throttle path computations per NPC and share paths for groups.
7. Add navigation modifiers or links for doors, ladders, and one-way drops.
8. Test in the real map, including stairs, ramps, and tight doorways.

## Quality checks

- NPCs reach targets without clipping through walls.
- Stuck NPCs recover within a few seconds.
- Pathfinding cost stays acceptable with full enemy counts.
- NPCs do not jitter at waypoints or overshoot turns.

## Pitfalls

- Computing a path every frame per NPC melts server performance.
- Agent radius mismatches cause wall scraping and stuck states.
- Pathfinding ignores moving players; add local avoidance spacing.
- Long paths across huge maps need intermediate goals.

## Server authority

NPC movement and attacks resolve on the server so all players see consistent behavior.

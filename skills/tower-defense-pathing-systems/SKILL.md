---
name: tower-defense-pathing-systems
description: Design fixed, branching, and player-built enemy paths for tower defense games.
---

# Tower Defense Pathing Systems

Design fixed, branching, and player-built enemy paths for tower defense games.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Enemies need readable routes from spawn to base
- Towers should reshape routes without trapping enemies
- Maps mix ground, flying, and burrowing units

## Workflow
1. **Define path types** — Mark fixed lanes, open-field flow fields, air lanes, and blocked tiles separately in map data.
   Verify this step in a playable build or simulation before moving on.
2. **Build a flow field** — Run BFS/Dijkstra from the base over walkable tiles; each tile stores next-step direction and distance.
   Verify this step in a playable build or simulation before moving on.
3. **Validate placement** — Tentatively block a tile for a new tower, recompute reachability, reject placements that seal every route.
   Verify this step in a playable build or simulation before moving on.
4. **Handle unit classes** — Give flyers straight or waypoint routes, burrowers tunnel nodes, and heavies wider clearance checks.
   Verify this step in a playable build or simulation before moving on.
5. **Add path preview** — Draw the current route and show the rerouted line in a different color before the player confirms placement.
   Verify this step in a playable build or simulation before moving on.
6. **Prevent oscillation** — Add small per-unit lane offsets and separation steering so a column does not stack on one pixel.
   Verify this step in a playable build or simulation before moving on.
7. **Repath on change** — When towers are sold or destroyed, update the flow field once and let units adopt it at the next tile.
   Verify this step in a playable build or simulation before moving on.
8. **Test edge maps** — Try one-tile corridors, mazes, bridges, and spawns that merge, checking for dead ends and loops.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] No legal placement can fully block ground enemies
- [ ] Preview route matches the route enemies actually take
- [ ] Units separate visually but stay on valid tiles
- [ ] Repathing causes no teleporting or backward jitter

## Pitfalls
- Recomputing A* per enemy every frame instead of sharing a flow field
- Allowing maze exploits that make range towers hit one tile forever
- Forgetting flying units when balancing anti-air coverage
- Path preview that lies, destroying player trust

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

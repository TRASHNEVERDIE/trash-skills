---
name: roblox-astar-grid-pathfinding-custom
description: Implement custom A* grid pathfinding in Luau for cases PathfindingService cannot handle.
---

# Roblox A* Grid Pathfinding Custom

PathfindingService is great until you need tile costs, doors, or hundreds of cheap paths.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Grid-based tactics, tower defense, or farming plots
- Tiles have movement costs like mud, roads, or danger zones
- Many agents need paths every second
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Represent the grid compactly.** Flat array of cost values indexed by x + z*width; 0 means blocked.
   Test it with two Studio players so replication gaps show up immediately.
2. **Use a binary heap open list.** A linear scan open list turns A* quadratic on large grids.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Pick an admissible heuristic.** Manhattan for 4-direction, octile for 8-direction; never overestimate true cost.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Prevent corner cutting.** Diagonal moves require both orthogonal neighbors to be walkable.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Smooth the final path.** String-pull waypoints with line-of-sight checks so movement does not look robotic.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Budget recomputes.** Stagger path requests across frames and cache paths for shared destinations.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Paths respect tile costs, preferring roads over mud.
- Blocked destinations return failure quickly, not a full-grid scan.
- 100 simultaneous requests stay inside the frame budget.
- Agents never cut corners through walls.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Recomputing every agent's path every frame.
- Using Euclidean distance with 4-direction movement, breaking optimality.
- Storing grid nodes as Instances or tables per cell in a huge map.
- Running pathfinding on the client and trusting the resulting movement.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

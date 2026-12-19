---
name: roblox-procedural-dungeon-room-graph
description: Generate dungeons from a room graph so layouts are varied but always completable.
---

# Roblox Procedural Dungeon Room Graph

Random rooms connected at random produce soft-locks. Generate the graph first, geometry second.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Roguelike or dungeon-crawler runs need fresh layouts
- Hand-built maps are exhausted by repeat players
- Boss, shop, and treasure rooms need placement rules
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Place rooms on a grid.** Scatter room rectangles with minimum spacing; reject overlaps during placement.
   Test it with two Studio players so replication gaps show up immediately.
2. **Build a spanning tree.** Connect room centers with a minimum spanning tree so every room is reachable.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Add loop edges sparingly.** Extra connections create shortcuts; cap them so the dungeon still has a spine.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Assign special rooms by distance.** Boss at the farthest node, shop mid-depth, treasure on dead ends.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Carve corridors between doors.** Align door positions on shared walls; corridors follow graph edges, not straight lines through rooms.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Validate before spawning.** Flood-fill from spawn and confirm boss and exit are reachable before players teleport in.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- 100 generated seeds all pass reachability validation.
- Boss room is never adjacent to spawn.
- Dead ends contain rewards often enough to feel intentional.
- Generation finishes before players notice a loading hitch.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Placing geometry first and hoping connections line up.
- Seeding with math.random without recording the seed for bug reports.
- Letting corridor carving cut through special rooms.
- Trusting client-reported room completion to unlock the boss door.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

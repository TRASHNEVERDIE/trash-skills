---
name: procedural-dungeon-room-graphs
description: Generate dungeons from room graphs with locks, loops, and guaranteed solvability.
---

# Procedural Dungeon Room Graphs

Generate dungeons from room graphs with locks, loops, and guaranteed solvability.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Random dungeons are sometimes impossible
- Layouts feel like identical corridors
- Keys and bosses spawn in wrong order

## Workflow
1. **Generate the graph first** — Nodes are rooms with roles (start, combat, treasure, boss), edges are doors.
   Verify this step in a playable build or simulation before moving on.
2. **Critical path plus branches** — A main route with optional loops and dead ends holding rewards.
   Verify this step in a playable build or simulation before moving on.
3. **Lock and key placement** — Keys on the reachable side of their locks; verify by graph traversal.
   Verify this step in a playable build or simulation before moving on.
4. **Room templates with sockets** — Handmade room pieces connect at typed doors, preserving authored quality.
   Verify this step in a playable build or simulation before moving on.
5. **Difficulty by depth** — Enemy budget scales with graph distance from start, not random rolls.
   Verify this step in a playable build or simulation before moving on.
6. **Seeded generation** — Same seed, same dungeon, enabling bug reports and daily challenges.
   Verify this step in a playable build or simulation before moving on.
7. **Validation pass** — Flood-fill from start confirms boss reachable and no orphan rooms before spawning.
   Verify this step in a playable build or simulation before moving on.
8. **Decorate by theme rules** — Props, lighting, and hazards placed by room role and biome.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Every generated dungeon is solvable
- [ ] Seed reproduces the exact layout
- [ ] Loops and shortcuts exist alongside dead ends
- [ ] Difficulty rises with depth

## Pitfalls
- Pure random rooms with no critical path
- Key behind its own locked door
- Identical room shapes everywhere
- Validation skipped for speed

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

---
name: rts-unit-command-ai
description: Design RTS unit selection, formations, pathfinding, and attack-move behavior.
---

# RTS Unit Command AI

Design RTS unit selection, formations, pathfinding, and attack-move behavior.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Armies clump, stutter, or take absurd routes
- Control groups and formations feel unreliable
- Large battles melt performance

## Workflow
1. **Selection model** — Drag box, control groups, subgroups by type, and double-click select-all-of-type on screen.
   Verify this step in a playable build or simulation before moving on.
2. **Formation movement** — Assign slots around a destination facing; units arrive in shape instead of a blob.
   Verify this step in a playable build or simulation before moving on.
3. **Shared pathfinding** — Flow fields or navmesh corridors for groups, local avoidance for unit-to-unit separation.
   Verify this step in a playable build or simulation before moving on.
4. **Command queue** — Shift-queue move, attack-move, patrol, and hold-position with distinct icons and behavior.
   Verify this step in a playable build or simulation before moving on.
5. **Target acquisition rules** — Attack-move engages in range, move ignores, hold position never chases; document each.
   Verify this step in a playable build or simulation before moving on.
6. **Stuck detection** — Units that make no progress repath or nudge aside instead of vibrating forever.
   Verify this step in a playable build or simulation before moving on.
7. **Performance budget** — Cap path requests per frame, stagger repaths, and pool projectiles and effects.
   Verify this step in a playable build or simulation before moving on.
8. **Replay and observer tools** — Deterministic simulation or recorded commands enable replays and debugging.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Armies arrive in formation, not a blob
- [ ] Attack-move and move behave distinctly
- [ ] No unit vibrates stuck on terrain
- [ ] Frame rate holds at maximum army size

## Pitfalls
- Per-unit A* for hundreds of units each frame
- Units chasing enemies across the map uncommanded
- Control groups overwritten by accident
- Pathing through friendly bases causing gridlock

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

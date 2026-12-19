---
name: match-three-board-systems
description: Design match-3 boards, cascades, special tiles, and level goals.
---

# Match-Three Board Systems

Design match-3 boards, cascades, special tiles, and level goals.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Boards deadlock or cascade forever
- Levels are luck, not skill
- Special tiles feel weak or overpowered

## Workflow
1. **Board generation without initial matches** — Fill avoiding triples, guarantee at least one legal move.
   Verify this step in a playable build or simulation before moving on.
2. **Deadlock detection** — Scan for possible moves after each cascade; reshuffle with animation when none exist.
   Verify this step in a playable build or simulation before moving on.
3. **Cascade rules** — Gravity, refill from top, and chain multipliers that reward planning.
   Verify this step in a playable build or simulation before moving on.
4. **Special tiles by match shape** — Four-in-line, L/T shapes, and five-in-line create distinct, combinable specials.
   Verify this step in a playable build or simulation before moving on.
5. **Goal variety** — Score, clear jelly, collect items, escort objects down; rotate goals across levels.
   Verify this step in a playable build or simulation before moving on.
6. **Move limits versus timers** — Move limits suit planning, timers suit pressure; do not mix both harshly.
   Verify this step in a playable build or simulation before moving on.
7. **Difficulty via board shape** — Blockers, holes, and locked tiles change strategy more than target numbers.
   Verify this step in a playable build or simulation before moving on.
8. **Hint system** — After idle seconds, highlight a possible move, preferring non-optimal hints.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Boards always have a legal move or reshuffle
- [ ] Specials combine in predictable ways
- [ ] Goals rotate across level sets
- [ ] Cascades resolve without infinite loops

## Pitfalls
- Random boards with no possible moves
- Difficulty only from higher score targets
- Special tiles weaker than normal matches
- Refill luck deciding win or lose

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

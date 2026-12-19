---
name: physics-puzzle-mechanics
description: Build physics puzzles around stacking, momentum, fluids, or destruction that solve reliably.
---

# Physics Puzzle Mechanics

Build physics puzzles around stacking, momentum, fluids, or destruction that solve reliably.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Physics solutions work once, then fail randomly
- Players brute-force instead of solving
- Performance or stability breaks with many bodies

## Workflow
1. **Pick one core verb** — Stack, swing, launch, pour, or demolish; every level explores that verb deeper.
   Verify this step in a playable build or simulation before moving on.
2. **Deterministic tuning** — Fixed timestep, capped velocities, and sleeping bodies keep solutions repeatable.
   Verify this step in a playable build or simulation before moving on.
3. **Readable materials** — Wood, stone, ice, and explosive objects look and sound distinct before interaction.
   Verify this step in a playable build or simulation before moving on.
4. **Teach by level order** — Introduce one material or tool per level, then combine previously taught ideas.
   Verify this step in a playable build or simulation before moving on.
5. **Forgiving win checks** — Goal zones with tolerance and settle timers, not pixel-perfect final positions.
   Verify this step in a playable build or simulation before moving on.
6. **Reset fast** — One-button instant reset and undo encourage experimentation without punishment.
   Verify this step in a playable build or simulation before moving on.
7. **Limit body count** — Budget active rigid bodies per level; merge or sleep distant props.
   Verify this step in a playable build or simulation before moving on.
8. **Anti-brute-force** — Limited pieces or moves reward intended solutions while allowing creative ones.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Intended solution works ten times in a row
- [ ] Reset is instant and free
- [ ] Materials are readable at a glance
- [ ] Frame rate holds at maximum body count

## Pitfalls
- Random physics deciding success
- Solutions requiring pixel precision
- Too many bodies causing jitter explosions
- Punishing experimentation with slow resets

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

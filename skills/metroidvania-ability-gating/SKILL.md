---
name: metroidvania-ability-gating
description: Structure exploration around ability unlocks that open new routes in a connected world.
---

# Metroidvania Ability Gating

Structure exploration around ability unlocks that open new routes in a connected world.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- A connected map needs locks that abilities, not keys, open
- Backtracking feels like chores instead of discovery
- Optional areas must reward exploration without blocking progress

## Workflow
1. **Draw the gate graph** — Nodes are regions, edges list the ability required; verify a valid order from start to finale.
   Verify this step in a playable build or simulation before moving on.
2. **Make each ability multi-use** — A dash crosses gaps, dodges, and breaks cracked walls, so unlocks recontextualize old rooms.
   Verify this step in a playable build or simulation before moving on.
3. **Tease before gating** — Show the unreachable ledge or door early so players remember it when the ability arrives.
   Verify this step in a playable build or simulation before moving on.
4. **Open shortcuts on return** — One-way doors, elevators, and breakable walls shorten backtracking after first traversal.
   Verify this step in a playable build or simulation before moving on.
5. **Place optional rewards behind late abilities in early areas, but never required items behind optional content.** — 
   Verify this step in a playable build or simulation before moving on.
6. **Vary gate types** — Movement, combat, environmental, and knowledge gates prevent a single repeated lock.
   Verify this step in a playable build or simulation before moving on.
7. **Check sequence breaks** — Decide which skips are welcome speedrun tech and which break story flags.
   Verify this step in a playable build or simulation before moving on.
8. **Map readability** — Distinct silhouettes and landmarks per region so players navigate by memory, not only the map screen.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Gate graph has a valid completion order
- [ ] Every ability is useful in at least three contexts
- [ ] Backtracking routes are shorter than first visits
- [ ] No required item sits behind an optional gate

## Pitfalls
- Ability used once, then never again
- Identical colored doors as the only lock type
- Long empty corridors on every return trip
- Sequence break that soft-locks a story flag

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

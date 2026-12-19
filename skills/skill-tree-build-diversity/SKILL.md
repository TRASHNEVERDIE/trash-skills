---
name: skill-tree-build-diversity
description: Design skill trees where multiple builds are viable and choices are hard to undo lightly.
---

# Skill Tree Build Diversity

Design skill trees where multiple builds are viable and choices are hard to undo lightly.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- One build dominates the meta
- Tree nodes are boring percent boosts
- Respec rules punish experimentation

## Workflow
1. **Tree topology with identity** — Branches represent playstyles; crossing branches costs points and creates hybrids.
   Verify this step in a playable build or simulation before moving on.
2. **Notable nodes bend rules** — Keystones change how a skill works, minor nodes support the path to them.
   Verify this step in a playable build or simulation before moving on.
3. **Point economy** — Total points force choosing roughly two branches, never everything.
   Verify this step in a playable build or simulation before moving on.
4. **Build-defining early** — First notable reachable quickly so identity forms in the first hours.
   Verify this step in a playable build or simulation before moving on.
5. **Synergy checks** — Simulate damage, defense, and utility for main builds at several levels.
   Verify this step in a playable build or simulation before moving on.
6. **Respec with cost, not lock** — Cheap early, moderate later, free after major balance patches.
   Verify this step in a playable build or simulation before moving on.
7. **UI clarity** — Search, path highlighting, and preview of stat changes before confirming points.
   Verify this step in a playable build or simulation before moving on.
8. **Dead node audit** — Nodes nobody takes get redesigned or removed each balance pass.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] At least three builds clear endgame content
- [ ] Keystones change play, not only numbers
- [ ] Players cannot take every branch
- [ ] Respec allows experimentation

## Pitfalls
- Percent-only nodes everywhere
- One mandatory path through the tree
- Respec so expensive players copy guides
- Nodes that are traps with no use case

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

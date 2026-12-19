---
name: visual-novel-branching-structure
description: Structure visual novel routes, flags, and endings so choices matter without explosion of content.
---

# Visual Novel Branching Structure

Structure visual novel routes, flags, and endings so choices matter without explosion of content.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Branches multiply beyond what you can write
- Choices feel cosmetic
- Players cannot reach endings they aimed for

## Workflow
1. **Choose a structure** — Linear with choices, branching routes, or hub-and-spoke; match it to writing capacity.
   Verify this step in a playable build or simulation before moving on.
2. **Flag design** — A small set of named variables (affection, clues, morality) instead of hundreds of one-off flags.
   Verify this step in a playable build or simulation before moving on.
3. **Converge and diverge** — Branches split for scenes, then rejoin at shared beats to control scope.
   Verify this step in a playable build or simulation before moving on.
4. **Gate endings by accumulated state** — Endings check flag thresholds, not one final choice.
   Verify this step in a playable build or simulation before moving on.
5. **Foreshadow route locks** — Signal when a choice commits to a route so players can save deliberately.
   Verify this step in a playable build or simulation before moving on.
6. **Skip and backlog tools** — Read-text skip, auto mode, and a flowchart or chapter select respect replay time.
   Verify this step in a playable build or simulation before moving on.
7. **Write choice consequences visibly** — Immediate reaction plus later callback proves the choice registered.
   Verify this step in a playable build or simulation before moving on.
8. **Test all paths** — Automated flag simulation or a route map verifies every ending is reachable.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Every ending is reachable and verified
- [ ] Choices show immediate and later effects
- [ ] Route locks are signaled before commitment
- [ ] Replay tools respect the player's time

## Pitfalls
- Branch explosion with unfinished routes
- Fake choices with identical next lines
- One wrong early choice silently ruining an ending
- No skip for already-read text

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

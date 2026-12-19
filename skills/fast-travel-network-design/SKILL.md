---
name: fast-travel-network-design
description: Design fast travel points, costs, and unlock rules that respect world scale and exploration.
---

# Fast Travel Network Design

Design fast travel points, costs, and unlock rules that respect world scale and exploration.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Fast travel makes the world feel like a menu.
- Without it, backtracking wastes player time.
- Unlock rules confuse or frustrate.

## Inputs to gather

- World size and traversal methods
- Quest structure and backtracking frequency
- Economy or time costs under consideration

## Workflow

1. **Place points at hubs.** Towns, camps, and dungeon entrances; spacing matched to traversal speed.
2. **Unlock by visiting.** First arrival on foot earns the shortcut; discovery stays meaningful.
3. **Decide costs honestly.** Free, currency, or time-passage costs each shape behavior; pick one and communicate.
4. **Restrict during danger.** No fast travel in combat or scripted sequences, with clear feedback.
5. **Show travel consequences.** Time of day, respawns, or world state changes previewed before confirming.
6. **Keep journeys valuable.** Roads hold events and resources so walking remains a real choice.
7. **Map UI clarity.** Travel points distinct from other markers; current location obvious.

## Quality checks

- [ ] Backtracking tedium is gone without trivializing exploration.
- [ ] Players understand unlock and restriction rules immediately.
- [ ] World still feels connected, not a level select.
- [ ] Travel costs never soft-lock a broke player.

## Pitfalls

- Fast travel point inside every dungeon room.
- Costs so high players hoard and walk anyway.
- Unlocking points never visited via map purchase.
- Loading screens longer than walking would have been.

**Deliverable:** A travel point map with unlock, cost, and restriction rules.

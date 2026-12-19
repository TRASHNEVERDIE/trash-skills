---
name: idle-incremental-prestige-math
description: Balance idle game production, costs, and prestige resets with sound exponential math.
---

# Idle Incremental Prestige Math

Balance idle game production, costs, and prestige resets with sound exponential math.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Progress stalls for days or finishes in an hour
- Prestige feels like losing everything
- Offline earnings break the economy

## Workflow
1. **Core formulas first** — Cost growth multiplier, production per generator, and payback time per purchase.
   Verify this step in a playable build or simulation before moving on.
2. **Prestige currency from lifetime earnings** — Square-root or log scaling so each reset requires meaningfully more.
   Verify this step in a playable build or simulation before moving on.
3. **Prestige upgrades that change play** — Automation, new generators, and multipliers, not only percent boosts.
   Verify this step in a playable build or simulation before moving on.
4. **Milestone unlocks** — Generator counts grant multipliers, creating goals between prestige resets.
   Verify this step in a playable build or simulation before moving on.
5. **Offline earnings capped** — Full rate for some hours, reduced after, so checking in still matters.
   Verify this step in a playable build or simulation before moving on.
6. **Simulate time-to-milestone** — Model a player buying optimally and one buying casually; both should progress.
   Verify this step in a playable build or simulation before moving on.
7. **Anti-wall design** — No gap longer than a session without a meaningful purchase or unlock.
   Verify this step in a playable build or simulation before moving on.
8. **Number formatting** — K, M, B, scientific notation options, and consistent rounding in UI.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Prestige runs get faster each cycle
- [ ] No multi-day stall without progress
- [ ] Offline gains help but do not skip play
- [ ] Casual and optimal buyers both advance

## Pitfalls
- Prestige that resets more than it grants
- Cost growth so steep numbers freeze
- Offline earnings exceeding active play
- Upgrades that are pure percent with no decisions

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

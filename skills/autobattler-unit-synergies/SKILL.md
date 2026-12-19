---
name: autobattler-unit-synergies
description: Design auto-battler units, traits, tiers, and shop odds that create draft tension.
---

# Autobattler Unit Synergies

Design auto-battler units, traits, tiers, and shop odds that create draft tension.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Players copy one composition every match
- Shop odds make early or late units feel wrong
- Traits are either mandatory or ignored

## Workflow
1. **Define unit roles** — Frontline, carry, support, and disruptor; every cost tier needs each role represented.
   Verify this step in a playable build or simulation before moving on.
2. **Traits reward commitment with breakpoints** — Two, four, six of a trait give escalating, readable bonuses.
   Verify this step in a playable build or simulation before moving on.
3. **Shop odds by level** — Publish internally the probability table per player level and tune when 4- and 5-costs appear.
   Verify this step in a playable build or simulation before moving on.
4. **Shared pool limits** — Finite copies per unit create contesting; show remaining copies to make scouting matter.
   Verify this step in a playable build or simulation before moving on.
5. **Economy tension** — Interest thresholds, win/lose streaks, and leveling costs force save-versus-spend decisions.
   Verify this step in a playable build or simulation before moving on.
6. **Counterplay in positioning** — Range, targeting rules, and assassins make placement a skill, not decoration.
   Verify this step in a playable build or simulation before moving on.
7. **Item system with choice** — Components combine into items that suit different carries, avoiding one best item.
   Verify this step in a playable build or simulation before moving on.
8. **Simulate lobbies** — Bot-test compositions against each other to find unbeatable boards before players do.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Multiple compositions can reach top four
- [ ] Contesting a unit visibly hurts both players
- [ ] Positioning changes fight outcomes
- [ ] Economy decisions matter as much as luck

## Pitfalls
- One trait breakpoint that wins by itself
- 5-cost units that obsolete entire boards
- Hidden shop odds players cannot plan around
- Items with a single correct recipient

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

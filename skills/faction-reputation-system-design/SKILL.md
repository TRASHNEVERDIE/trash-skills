---
name: faction-reputation-system-design
description: Design faction reputation with ranks, rivalries, services, and consequences that shape player choices.
---

# Faction Reputation System Design

Design faction reputation with ranks, rivalries, services, and consequences that shape player choices.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Reputation is a number that changes nothing.
- Helping one faction never angers its rivals.
- Grinding repeatable tasks maxes every faction.

## Inputs to gather

- Faction list, values, and rivalries
- Services and rewards per rank
- How reputation decays or is forgiven

## Workflow

1. **Define ranks with unlocks.** Each rank grants concrete access: shops, quests, areas, allies.
2. **Wire rivalries.** Gains with one faction cost standing with enemies, with warnings before point of no return.
3. **Source reputation from choices.** Quest outcomes and witnessed actions, not only repeatable grind.
4. **Add memory and decay.** Crimes fade or can be paid off; heroic deeds remembered longer.
5. **Show standing clearly.** UI explains current rank, next unlock, and recent changes with reasons.
6. **Let NPCs react.** Greetings, prices, and patrol behavior reflect standing.
7. **Cap grind value.** Repeatable tasks give diminishing reputation past certain ranks.

## Quality checks

- [ ] Players make real trade-offs between factions.
- [ ] Rank-ups unlock things players actually want.
- [ ] Reputation changes are explained when they happen.
- [ ] A ruined reputation is recoverable through designed paths.

## Pitfalls

- All factions maxable simultaneously with no conflict.
- Reputation loss from unseen, unwitnessed actions.
- Ranks that only change a title.
- Prices changing with no visible reason.

**Deliverable:** A faction matrix with ranks, rivalries, unlocks, and recovery paths.

---
name: turn-based-initiative-combat-design
description: Design turn-based combat initiative, action economy, and turn order readability for RPGs and tactics games.
---

# Turn-Based Initiative Combat Design

Design turn-based combat initiative, action economy, and turn order readability for RPGs and tactics games.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Turn order feels random and plans fall apart unfairly.
- Battles drag because every unit acts slowly.
- Speed stats either dominate or do nothing.

## Inputs to gather

- Party and enemy counts per battle
- Action types: move, attack, skill, item, defend
- Speed stat range and growth

## Workflow

1. **Choose initiative model.** Fixed rounds, speed-based order, or timeline/ATB — each changes planning depth.
2. **Show the turn order.** Visible queue with next-round preview so players can plan combos.
3. **Define action economy.** Move plus action, or action points; bonus actions capped to prevent loops.
4. **Make speed meaningful but bounded.** Speed shifts order within limits; slowest unit still acts regularly.
5. **Add delay and interrupt tools.** Skills that push/pull turns create tactics beyond damage.
6. **Speed up presentation.** Animation skip, fast-forward, and simultaneous enemy moves keep battles brisk.
7. **Balance first-turn advantage.** Ambush and initiative bonuses tested so going first is not auto-win.

## Quality checks

- [ ] Players can predict and plan around turn order.
- [ ] Average battle length hits target at intended level.
- [ ] Speed investment has visible, bounded payoff.
- [ ] No infinite turn loops from action economy exploits.

## Pitfalls

- Hidden random order making strategy impossible.
- Every enemy acting before the party at battle start.
- Animations so slow players avoid combat.
- Action points letting one unit solo encounters.

**Deliverable:** An initiative model spec with turn queue UI and action economy rules.

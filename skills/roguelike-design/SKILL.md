---
name: roguelike-design
description: Design roguelike and roguelite runs with procedural variety, meaningful choices, and meta-progression.
---

# Roguelike Design

A roguelike run should tell a story: early choices shape late power, death teaches something, and no two runs solve problems identically. Variety must change decisions, not just numbers.

## When to use

- Designing run structure, permadeath, and meta-progression.
- Creating item pools, synergies, and build variety.
- Balancing procedural levels, enemy scaling, and boss gates.
- Fixing runs that feel samey, unfair, or decided by luck alone.

## Workflow

1. **Define run shape** — Length, floors/zones, boss gates, and where power spikes and rest points occur.
   - A 20-minute and a 2-hour run need different pacing.

2. **Build choice architecture** — Offer 1-of-3 rewards, shops, and risk/reward rooms so players author their build.
   - Choices must exclude each other to matter.

3. **Design synergies** — Items that modify verbs (split, bounce, ignite) combine; flat +5% damage does not create stories.
   - Tag items by mechanic to spot combo potential.

4. **Generate readable levels** — Procedural layouts with guaranteed paths, readable rooms, and handcrafted set pieces mixed in.
   - Validate generation with automated reachability checks.

5. **Scale threat and power** — Enemy stats, density, and elite modifiers grow with floor; player power grows through build, not only levels.
   - Simulate or spreadsheet expected DPS and survivability.

6. **Make death instructive** — Death screen shows cause, build summary, and one unlocked insight or option for next run.
   - Meta-progression should widen options more than raw power.

7. **Control randomness** — Pity timers, seeded runs, banish/reroll, and weighted pools prevent dead runs.
   - Luck should bend runs, not decide them at minute two.

8. **Test run diversity** — Play or simulate many runs; check win rate, build variety, and which items are always/never picked.
   - Dead items need redesign, not small buffs forever.

## Quality checks

- [ ] Different runs produce visibly different builds and strategies.
- [ ] Deaths teach a lesson or unlock a new option.
- [ ] No run is unwinnable due to early random generation.
- [ ] Item pick rates show real choices, not one dominant option.
- [ ] Run length and difficulty curve match the target session.

## Pitfalls

- **Meta power creep**: Permanent stat grinding trivialises early game and gates fun behind hours.
- **Random without agency**: Pure luck rewards remove decision-making; add choices and rerolls.
- **Content bloat**: Hundreds of near-identical items dilute pools; fewer, stronger synergies win.
- **Unfair spikes**: Elite combinations that delete builds without counterplay feel rigged.
- **Samey generation**: Procedural rooms with identical decisions are just shuffled sameness.

---
name: game-economy-design
description: Design balanced game economies with sources, sinks, currencies, and progression pacing.
---

# Game Economy Design

Every currency needs a source, a sink, and a reason to care. Model flow over time, watch inflation, and make spending decisions interesting rather than obvious.

## When to use

- Designing currencies, shops, crafting costs, and reward tables.
- Fixing inflation, useless gold, or grindy progression.
- Balancing free rewards against optional purchases ethically.
- Planning live economy adjustments without breaking player trust.

## Workflow

1. **List currencies and purpose** — Each currency: how earned, how spent, cap, and what decision it creates; delete redundant ones.
   - Soft currency for routine, hard currency sparingly if at all.

2. **Map sources and sinks** — Quantify income per hour by activity and mandatory/optional spending per progression stage.
   - Sinks must scale with income or money becomes meaningless.

3. **Build a pacing model** — Spreadsheet time-to-afford key items for casual, average, and hardcore play patterns.
   - Target session goals: something meaningful each session.

4. **Price with anchors** — Set a few reference prices (potion, upgrade, mount) and derive others relative to time value.
   - Players judge prices by hours, not raw numbers.

5. **Design interesting spending** — Competing upgrades, consumables vs permanent power, and respec options create choices.
   - One obviously correct purchase is not a decision.

6. **Control inflation** — Repair, fees, consumables, cosmetics, and diminishing returns absorb surplus.
   - Monitor median wallet size, not only averages skewed by heavy spenders.

7. **Protect fairness** — Earned power should not be sold in competitive contexts; disclose odds for random rewards.
   - No confusing multi-step currency conversions.

8. **Instrument and adjust** — Track earn/spend by source, item pick rates, and progression speed; tune in small, communicated steps.
   - Never silently devalue saved currency.

## Quality checks

- [ ] Players regularly face real spending choices, not hoarding or starvation.
- [ ] Time-to-afford matches intended pacing for each player segment.
- [ ] No currency becomes useless or infinitely inflates.
- [ ] Random rewards disclose odds and have pity or direct-purchase paths.
- [ ] Economy changes are measured, small, and communicated.

## Pitfalls

- **Source without sink**: Endless income with nothing to buy makes rewards feel worthless.
- **Sink without source**: Mandatory costs exceeding income create grind walls.
- **Too many currencies**: Players cannot value what they cannot track; consolidate.
- **Pay-to-win creep**: Selling competitive power destroys trust and matchmaking fairness.
- **Silent nerfs**: Devaluing savings without notice feels like theft; communicate and compensate.

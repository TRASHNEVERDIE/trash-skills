---
name: roblox-survival-needs-system
description: Model hunger, thirst, temperature, and sleep as interacting survival needs.
---

# Roblox Survival Needs System

Model hunger, thirst, temperature, and sleep as interacting survival needs.

## When to use

Use needs systems when survival pressure should drive exploration and base building.

- Hunger and thirst draining at different rates.
- Temperature by biome, clothing, and shelter.
- Sleep or energy limiting night activity.

## Workflow

1. Define each need's drain rate, warning thresholds, and penalties.
2. Tick needs on the server at intervals, not every frame.
3. Let food and drink restore specific needs with diminishing returns.
4. Apply penalties as stages: warning, debuff, health drain.
5. Make shelter, fire, and clothing modify temperature loss.
6. Show needs as icons with clear states, not just bars.
7. Tune so a day cycle needs roughly two meals and one drink.
8. Provide early-game abundance; scarcity belongs to late zones.

## Quality checks

- Needs create decisions, not constant babysitting.
- Penalties are telegraphed before health loss starts.
- Consumables restore exactly their stated values.
- Offline players do not starve to death while away.

## Pitfalls

- Too many needs overwhelm new players; introduce gradually.
- Drain rates ignoring activity level feel arbitrary.
- Health drain from needs plus combat double-punishes.
- Client-side need values invite tampering; keep server authority.

## Server authority

Need values and penalties live on the server; eating is a validated server action.

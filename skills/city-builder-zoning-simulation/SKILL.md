---
name: city-builder-zoning-simulation
description: Design zoning, services, traffic, and budgets for a city-building simulation.
---

# City Builder Zoning Simulation

Design zoning, services, traffic, and budgets for a city-building simulation.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Cities grow identically every time
- Services feel like radius circles with no depth
- Traffic or budget collapses feel unexplained

## Workflow
1. **Zone demand model** — Residential, commercial, and industrial demand respond to jobs, goods, and land value.
   Verify this step in a playable build or simulation before moving on.
2. **Land value layers** — Parks, pollution, noise, and services combine into a visible heatmap players can reason about.
   Verify this step in a playable build or simulation before moving on.
3. **Service coverage by road distance** — Fire, police, and health travel along networks, so layout matters beyond radius.
   Verify this step in a playable build or simulation before moving on.
4. **Traffic as flow** — Commute routes load roads; congestion feeds back into happiness and business profit.
   Verify this step in a playable build or simulation before moving on.
5. **Budget with levers** — Tax rates, service funding, and loans each have visible short- and long-term effects.
   Verify this step in a playable build or simulation before moving on.
6. **Milestones unlock tools** — Population thresholds grant new buildings and policies in a taught order.
   Verify this step in a playable build or simulation before moving on.
7. **Disasters and events** — Fires, shortages, and festivals test resilience without random city-ending punishment.
   Verify this step in a playable build or simulation before moving on.
8. **Explain failures** — Abandoned buildings state their cause (no power, no customers, high rent) on click.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Different layouts produce different cities
- [ ] Coverage follows roads, not just circles
- [ ] Every abandonment explains its cause
- [ ] Budget levers have readable trade-offs

## Pitfalls
- One optimal grid that solves everything
- Simulation numbers hidden from the player
- Traffic that ignores road hierarchy
- Punishment events with no counterplay

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

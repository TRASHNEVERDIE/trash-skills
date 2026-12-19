---
name: farming-sim-season-systems
description: Design crops, seasons, animals, and festivals for a cozy farming simulation.
---

# Farming Sim Season Systems

Design crops, seasons, animals, and festivals for a cozy farming simulation.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- One crop is always the correct choice
- Seasons change visuals but not decisions
- Days feel too short or too empty

## Workflow
1. **Crop economics table** — Seed cost, days to grow, yield, regrowth, and season per crop; profit per day must vary by risk.
   Verify this step in a playable build or simulation before moving on.
2. **Season identity** — Spring planting rush, summer watering load, autumn harvest value, winter planning and mining.
   Verify this step in a playable build or simulation before moving on.
3. **Watering as time budget** — Energy and day length limit field size until sprinklers automate the chore.
   Verify this step in a playable build or simulation before moving on.
4. **Animals on routines** — Feeding, affection, and products with quality tiers; neglect pauses production, not death spirals.
   Verify this step in a playable build or simulation before moving on.
5. **Festivals and birthdays** — Calendar events give goals between harvests and reasons to grow specific crops.
   Verify this step in a playable build or simulation before moving on.
6. **Processing adds value** — Kegs, preserves, and cooking convert crops into higher-margin goods with time cost.
   Verify this step in a playable build or simulation before moving on.
7. **Relationships and town** — Gifts, quests, and shop hours make the village a system, not a backdrop.
   Verify this step in a playable build or simulation before moving on.
8. **Year-two goals** — Community bundles, farm expansion, and collection completion sustain long play.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Profit-per-day differs by crop and season
- [ ] Each season changes what players do
- [ ] Automation arrives before chores become tedium
- [ ] Calendar events pull players forward

## Pitfalls
- A single crop dominating all seasons
- Winter with nothing meaningful to do
- Animal care as pure punishment
- Energy so low the day ends by noon

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

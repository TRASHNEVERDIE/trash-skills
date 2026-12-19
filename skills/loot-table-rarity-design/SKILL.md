---
name: loot-table-rarity-design
description: Design loot tables, rarity tiers, and drop rates that make rewards exciting and fair.
---

# Loot Table Rarity Design

Design loot tables, rarity tiers, and drop rates that make rewards exciting and fair.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Drops feel stingy or meaningless
- Rare items are weaker than common ones
- Players farm one enemy forever

## Workflow
1. **Rarity means identity** — Higher rarity adds effects or build options, not only bigger numbers.
   Verify this step in a playable build or simulation before moving on.
2. **Weighted tables with pity** — Bad-luck protection raises rare chance after dry streaks, disclosed to players.
   Verify this step in a playable build or simulation before moving on.
3. **Source identity** — Bosses, chests, and enemy types have signature drops worth targeting.
   Verify this step in a playable build or simulation before moving on.
4. **Smart loot balance** — Class-relevant drops are favored, but off-class finds enable alt characters.
   Verify this step in a playable build or simulation before moving on.
5. **Economy sinks** — Salvage, reroll, and crafting consume duplicates so no drop is worthless.
   Verify this step in a playable build or simulation before moving on.
6. **Drop presentation** — Beam, sound, and icon by rarity so excitement is readable across the room.
   Verify this step in a playable build or simulation before moving on.
7. **Simulate farming time** — Expected minutes to a target item must match design intent.
   Verify this step in a playable build or simulation before moving on.
8. **Trade rules decided early** — Bind on pickup/equip or free trade shapes drop rates fundamentally.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Rare items change builds, not just numbers
- [ ] Dry streaks are bounded by pity
- [ ] Each source has signature drops
- [ ] Duplicates convert into progress

## Pitfalls
- Rarity colors with identical effects
- Drop rates tuned by gut feeling
- One farm spot beating all content
- No sink for duplicate items

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

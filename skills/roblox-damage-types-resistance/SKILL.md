---
name: roblox-damage-types-resistance
description: Model damage types, resistances, and vulnerabilities for readable combat depth.
---

# Roblox Damage Types Resistance

Model damage types, resistances, and vulnerabilities for readable combat depth.

## When to use

Use typed damage when builds, elements, or armor should counter each other.

- Fire, frost, physical, and true damage channels.
- Armor that resists some types and fears others.
- Enemy weaknesses teaching weapon swapping.

## Workflow

1. Define damage types as a string union in one shared module.
2. Route all damage through a single service taking type, amount, and source.
3. Compute final damage: base, type multiplier, resistance, then flat reduction.
4. Cap total resistance below 100 percent so nothing is immune by accident.
5. Show floating numbers colored by type with resist or weak tags.
6. Log damage breakdowns in Studio for balance passes.
7. Give players a stats panel listing their resistances.
8. Design encounters so each type has moments to shine and struggle.

## Quality checks

- Every damage source declares a type; none bypass the service.
- Resistance math is unit-testable as a pure function.
- Players can tell why a hit was weak from feedback alone.
- True damage is rare and clearly labeled.

## Pitfalls

- Too many types dilute build identity and confuse players.
- Multiplicative stacking without caps creates invincible builds.
- Hidden resistances feel like bugs; surface them in UI.
- Healing through negative damage needs explicit rules.

## Server authority

Damage calculation happens on the server from validated hits, never from client amounts.

---
name: roblox-pet-egg-hatch-odds
description: Design egg hatching with published odds, pity timers, and duplicate handling.
---

# Roblox Pet Egg Hatch Odds

Design egg hatching with published odds, pity timers, and duplicate handling.

## When to use

Use this for pet collection where rarity odds must feel fair and be honestly disclosed.

- Eggs with common to legendary tiers.
- Pity guarantees after many unlucky hatches.
- Duplicates converting to currency or fusion material.

## Workflow

1. Define rarity weights per egg and display percentages in the hatch UI.
2. Roll on the server with a seeded random generator per hatch.
3. Add a pity counter per egg type guaranteeing a rare after N hatches.
4. Convert duplicates to a useful currency at a fair rate.
5. Animate hatches client-side after the server decides the result.
6. Log hatch outcomes to verify realized odds match published odds.
7. Price eggs so expected value feels fair against income rates.
8. Offer limited eggs with clear end dates, not fake scarcity.

## Quality checks

- Realized odds over thousands of hatches match published percentages.
- Pity triggers exactly at the stated count.
- Duplicates always grant the stated compensation.
- Hatch results cannot be rerolled by disconnecting.

## Pitfalls

- Hidden odds erode trust and may violate platform policy.
- Client-side rolls invite result tampering.
- Legendary rates too low make eggs feel like scams.
- Pity counters must persist across sessions.

## Server authority

The server rolls, records, and grants pets; the client only plays the reveal animation.

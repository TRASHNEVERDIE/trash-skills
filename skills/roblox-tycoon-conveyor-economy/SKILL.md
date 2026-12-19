---
name: roblox-tycoon-conveyor-economy
description: Build tycoon droppers, conveyors, and upgraders with a tuned cash economy.
---

# Roblox Tycoon Conveyor Economy

Build tycoon droppers, conveyors, and upgraders with a tuned cash economy.

## When to use

Use this for factory tycoons where dropper value, conveyor speed, and upgrade costs interlock.

- Droppers spawning ores or products on belts.
- Upgraders multiplying item value as they pass.
- Rebirth or prestige resetting the factory.

## Workflow

1. Model income per second per dropper tier before building geometry.
2. Move items with CFrame updates on the server or anchored tweening, pooled.
3. Apply upgrader multipliers once per item with a flag attribute.
4. Price buttons so each purchase pays back in a target time window.
5. Cap items on belts; pause droppers when the belt is full.
6. Save purchased buttons in the profile; rebuild factory on join.
7. Add offline earnings capped by hours to reward return visits.
8. Balance against session length: first rebirth within a few sessions.

## Quality checks

- Income rate matches the design spreadsheet within tolerance.
- Items never duplicate value through upgraders twice.
- Factory rebuilds exactly after rejoin.
- Belt item count stays bounded on full factories.

## Pitfalls

- Physics conveyors are unstable and expensive; fake the motion.
- Uncapped offline earnings inflate the economy.
- Button prices copied from other games rarely fit your income curve.
- Saving every item position is wasteful; save purchases only.

## Server authority

Cash is credited server-side when items sell; clients never report item values.

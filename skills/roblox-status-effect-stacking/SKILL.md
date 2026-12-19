---
name: roblox-status-effect-stacking
description: Design buffs and debuffs with stacking rules, durations, and clean expiry.
---

# Roblox Status Effect Stacking

Design buffs and debuffs with stacking rules, durations, and clean expiry.

## When to use

Use a status system when poison, slow, shield, and haste effects overlap in combat.

- Damage-over-time with refresh or stack rules.
- Slows that must not compound into a full stop.
- Shields absorbing before health.

## Workflow

1. Define each effect: duration, tick interval, stack rule, and dispel tags.
2. Store active effects per character in a server-side table with expiry times.
3. Choose stacking per effect: refresh, stack intensity, or independent instances.
4. Cap total slow and haste so movement stays playable.
5. Apply tick damage through the damage service with source credit.
6. Replicate effect icons and remaining time to the owner; icons only to others.
7. Cleanse by tag (poison, curse) for support abilities.
8. Clear effects on death and round reset; decide respawn persistence.

## Quality checks

- Effects expire on schedule even if the applier leaves.
- Stacking follows the documented rule in every test case.
- Movement speed returns exactly to baseline after slows end.
- UI timers match server expiry closely.

## Pitfalls

- Per-effect loops per player scale poorly; use one scheduler.
- Floating-point speed modifiers drift if added and removed asymmetrically.
- Uncapped DoT stacks melt bosses; cap stacks or boss resistance.
- Effects applied by clients must be rejected outright.

## Server authority

Effects are applied and ticked on the server; clients only render icons and particles.

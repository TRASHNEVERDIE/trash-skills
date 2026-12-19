---
name: roblox-stamina-sprint-system
description: Balance sprinting, stamina drain, and recovery so movement choices matter.
---

# Roblox Stamina Sprint System

Balance sprinting, stamina drain, and recovery so movement choices matter.

## When to use

Use stamina when sprint must be a resource: survival, horror, or tactical games.

- Sprint drain with delayed regeneration.
- Stamina costs shared with dash or heavy attacks.
- Exhaustion states that slow the player.

## Workflow

1. Set max stamina, drain rate, regen rate, and regen delay in config.
2. Track stamina on the server; replicate a rounded value for the HUD.
3. Drain only while actually moving at sprint speed.
4. Block sprint at zero until stamina recovers past a threshold.
5. Scale costs by encumbrance or armor class if the design needs it.
6. Show the bar only when not full to reduce HUD clutter.
7. Add audio cues: breathing at low stamina, recovery sigh.
8. Tune against map distances so sprint crosses key routes with tension.

## Quality checks

- Players cannot sprint forever by tapping the key.
- HUD value matches server stamina within a frame or two.
- Exhaustion never soft-locks movement.
- Upgrades that raise stamina apply immediately and persist.

## Pitfalls

- Client-tracked stamina is trivially faked; keep authority server-side.
- Regen during sprint creates infinite sprint at equilibrium.
- Harsh exhaustion frustrates more than it thrills; playtest.
- Stamina shared across too many actions starves core gameplay.

## Server authority

Speed changes are enforced server-side; the stamina bar is only a display.

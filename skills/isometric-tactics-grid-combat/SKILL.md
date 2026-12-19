---
name: isometric-tactics-grid-combat
description: Design isometric tactics combat with grid movement, height, facing, and turn order that rewards planning.
---

# Isometric Tactics Grid Combat

Tactics depth comes from position: height, flanking, and action economy turn simple attacks into decisions.

## When to use

- Turn-based battles feel like trading blows in place
- Height and cover rules confuse players
- Turn order makes fast units dominate

## Workflow

1. **Choose grid and movement rules**
   Square or hex, movement points versus tiles, and whether diagonal movement costs extra; document it in UI.

2. **Price actions in one economy**
   Move plus action, or two actions, or action points; consistent economy makes planning legible.

3. **Make height matter visibly**
   High ground grants accuracy or damage, shown in the forecast before committing.

4. **Reward facing and flanking**
   Back attacks and flanks boost hit chance; show threatened tiles so players can defend.

5. **Forecast every outcome**
   Hit chance, damage range, and counterattack shown pre-confirm; tactics players hate hidden math.

6. **Design maps as puzzles**
   Chokepoints, bridges, and elevation changes per map, with reinforcements telegraphed a turn ahead.

## Quality checks

- Players reposition for advantage instead of attacking in place
- Forecast UI matches actual outcomes
- Maps force different formations, not one death ball
- Turn order never lets one unit act twice before others move

## Pitfalls

- Hit chances so low that plans fail by coin flip
- Height rules that exist but are never shown
- Maps that are flat rectangles with decorative trees
- Reinforcements spawning on top of the party unannounced

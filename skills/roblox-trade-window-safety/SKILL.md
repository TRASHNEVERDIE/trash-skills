---
name: roblox-trade-window-safety
description: Build a trade window that prevents scams with locks, confirmations, and atomic swaps.
---

# Roblox Trade Window Safety

Build a trade window that prevents scams with locks, confirmations, and atomic swaps.

## When to use

Use this when players exchange items or currency directly in your game.

- Two-sided item and currency offers.
- Double-confirm flow with change resets.
- Trade history for dispute review.

## Workflow

1. Open trades only between nearby, consenting players with an invite step.
2. Show both offers with item names, rarities, and quantities clearly.
3. Any offer change unlocks both sides and restarts confirmation.
4. Require both players to lock, then both to confirm in a second step.
5. Execute the swap atomically server-side after re-validating ownership.
6. Log completed trades with timestamps and both inventories exchanged.
7. Block trading of bound or quest items at the data level.
8. Add a short cooldown after trades to prevent rapid-fire confusion.

## Quality checks

- Changing an offer after lock forces re-confirmation.
- Neither side can lose items if the other disconnects mid-trade.
- Traded items match exactly what both UIs displayed.
- Trade logs reconstruct any completed exchange.

## Pitfalls

- Trust trades outside the window are where scams happen; warn in UI.
- Similar-looking items need rarity colors and names, not icons alone.
- Currency fields must parse safely with caps and confirmation.
- Race conditions can duplicate items without atomic execution.

## Server authority

Ownership is re-checked and swapped on the server in one atomic operation.

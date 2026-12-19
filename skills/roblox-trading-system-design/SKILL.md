---
name: roblox-trading-system-design
description: Design a safe player-to-player trading system for your own Roblox Studio game with confirmation and anti-scam flow.
---

# Roblox Trading System Design

Trading is a trust system: both sides must see the same offer, any change resets confirmation, and the swap must be atomic on the server.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding item/currency trading between players in your own game
- Preventing scams, dupes, or last-second swap tricks
- Designing trade UI, history, and restrictions

## Workflow

1. Define tradeable assets: item instance ids and currency; bound/equipped/limited items untradeable in server data, not just greyed UI.
2. Session flow: request -> accept -> add offers -> both ready -> final confirm countdown -> server swap -> save both inventories.
3. Server state machine: one session per player, timeout, cancel on leave; reject trades in combat or when items are locked elsewhere.
4. Offer changes clear both Ready flags and highlight changed slot; show name, rarity, level, quantity in text, not icon alone.
5. Atomic execution: re-validate ownership of every offered instance at confirm; if any check fails, abort with no partial transfer.
6. Anti-scam UI: final summary of exact give/get, short confirm delay after last change, lopsided-trade warning without blocking legitimate gifts if allowed.
7. Persistence/log: save both players after success; log ids, items, timestamp for disputes; handle leaving during save.
8. Restrictions: level gates if needed, tax/currency caps to slow abuse, clear in-game rules.
9. Test scams: rapid swap, disconnect mid-confirm, same item in two sessions, negative currency, full inventory on receive.

### Confirm-time revalidation (sketch)

```luau
local function executeTrade(session)
  for _, offer in ipairs({session.a, session.b}) do
    for _, itemId in ipairs(offer.items) do
      if not ownsItem(offer.player, itemId) then return false, 'offer changed' end
    end
  end
  swapOffers(session) -- remove both, then grant both
  savePlayer(session.a.player); savePlayer(session.b.player)
  return true
end
```

## Quality checks

- [ ] Any offer change resets both confirmations and is highlighted
- [ ] Swap is atomic: failure means nobody loses items
- [ ] Same item cannot be promised in two trades at once
- [ ] Final screen shows exact give/get in readable text
- [ ] Disconnect, timeout, full-inventory cases handled
- [ ] Trade log exists for resolving disputes

## Pitfalls

- Trusting client item lists without ownership revalidation
- Confirm staying ready after other player swaps an item
- Saving one player before the other, creating dupes on leave
- Icon-only offers where similar items are easy to confuse
- Trading equipped/listed/locked items
- No timeout, so a session holds items hostage

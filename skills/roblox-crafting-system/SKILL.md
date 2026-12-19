---
name: roblox-crafting-system
description: Design a crafting system for your own Roblox Studio game with recipes, stations, and inventory validation.
---

# Roblox Crafting System

Crafting is an economy faucet and sink. Recipes, ingredient consumption, and output grants must be atomic on the server.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding crafting, cooking, smithing, or alchemy to your own game
- Balancing recipes, stations, unlocks, and crafting time
- Preventing duplication through lag or UI spam

## Workflow

1. Recipe table: id, output + quantity, ingredients {itemId,count}, station, unlock, craft time, xp.
2. Inventory model: stackable counts vs unique instances; server consumes by count/instance id accordingly.
3. Craft flow: client sends recipe + quantity intent; server validates station proximity, unlock, ingredients, space, then consumes+grants atomically.
4. Time/queue: instant basics, timed advanced queue; server tracks completion so rejoin does not dupe/lose output.
5. Unlocks: level/quest/discovery; locked recipes as silhouettes with hint if discovery matters.
6. UI: searchable list, have/need counts, max craftable, output stats; disable button client-side, re-validate server-side.
7. Economy: crafted value vs gathering time and shop price; crafting saves money or enables unique items, never prints currency.
8. Randomness only if communicated: success/quality/byproduct odds shown before crafting.
9. Test spam-click, disconnect mid-craft, full inventory, walk-away, exactly-enough ingredients.

### Atomic craft (server sketch)

```luau
local function craft(player, recipeId, qty)
  local recipe = Recipes[recipeId]; if not recipe then return false end
  qty = math.clamp(math.floor(qty), 1, 99)
  for itemId, need in pairs(recipe.ingredients) do
    if getCount(player, itemId) < need * qty then return false end
  end
  for itemId, need in pairs(recipe.ingredients) do removeItem(player, itemId, need * qty) end
  addItem(player, recipe.output, recipe.outputQty * qty)
  return true
end
```

## Quality checks

- [ ] Consume+grant atomic; no dupe on spam/disconnect
- [ ] Station, unlock, quantity server-validated
- [ ] UI have/need counts match server inventory
- [ ] No infinite currency loop via crafting
- [ ] Full inventory handled before consuming
- [ ] Random odds shown if randomness exists

## Pitfalls

- Granting output before removing ingredients
- Trusting client quantity without clamping
- Crafting anywhere when station required
- Output sell price above ingredient cost, printing money
- No space check, output deleted after consuming
- Hidden failure chance eating rare ingredients

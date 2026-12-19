---
name: roblox-pet-system
description: Build a pet system for your own Roblox Studio game with hatching, equipping, following, and stat bonuses.
---

# Roblox Pet System

Pets are inventory, economy, and visual companions at once. Keep ownership and bonuses on the server, and make following cheap and smooth on the client.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding collectible pets, eggs, or companions to your own game
- Implementing equip limits, pet stats, rarity, or trading hooks
- Optimizing many following pets without lag

## Workflow

1. Pet data: id, name, rarity, base stats/multiplier, model, icon in a ModuleScript; ownership as unique instances with id + level/xp.
2. Acquisition: egg/shop purchase validated on server (currency, price, odds); roll rarity on server with weighted table, grant and save before reveal.
3. Inventory UI: grid with rarity color, search/sort, equipped checkmark; UI reads replicated data, sends equip/unequip intents only.
4. Equip rules: max slots (upgradeable), no duplicate unique instance twice; server recomputes total multiplier on equip change.
5. Following: client-side smooth follow (RenderStepped, offset slots behind player); server tracks ownership, not per-frame pet positions.
6. Leveling/fusion: xp from gameplay, level caps, fuse duplicates into stronger variant; consumption validated on server to prevent duplication.
7. Persistence: save instances (unique id, def id, level) in DataStore with UpdateAsync/session care; load failure must not overwrite with empty data.
8. Performance: cap visible pets, simple models, pet collision/query off, reuse animations, hide distant players' pets if needed.
9. Economy: commons useful early, rares aspirational; publish egg odds in UI where required and keep paid odds honest.

### Weighted roll on server (sketch)

```luau
local function rollEgg(egg)
  local total = 0
  for _, entry in ipairs(egg.odds) do total += entry.weight end
  local roll = math.random() * total
  for _, entry in ipairs(egg.odds) do
    roll -= entry.weight
    if roll <= 0 then return entry.petId end
  end
end
```

## Quality checks

- [ ] Ownership, odds roll, equip, multiplier are server-decided
- [ ] Pets follow smoothly without colliding or jittering
- [ ] Inventory survives rejoin; failed load never wipes pets
- [ ] Equip limit/duplicate rules cannot be bypassed from client
- [ ] Egg odds shown match the server table
- [ ] Many players with max pets still perform acceptably

## Pitfalls

- Rolling rarity on client or trusting client pet ids for bonuses
- Saving pets by name only, collapsing duplicates/levels
- Pet models with collision pushing owner or others
- Per-frame RemoteEvents to move pets instead of local follow
- No cap on equipped/visible pets until server lags
- Deleting fusion ingredients before confirming result granted

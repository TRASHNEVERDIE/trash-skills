---
name: roblox-fishing-system
description: Build a fishing system for your own Roblox Studio game with casting, timing minigame, and loot tables.
---

# Roblox Fishing System

Fishing should be calm but not idle-proof: cast, wait with cues, timing catch, and a loot table whose odds players can understand.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding fishing rods, bait, fish collection, or fishing zones
- Designing catch timing, rarity, and fish selling
- Preventing auto-farm abuse while keeping it relaxing

## Workflow

1. Zones: water areas with loot tables, rod tier requirements, day/night/weather variants.
2. Cast: equip rod, client casts with animation, server records position/time, validates near valid water and not already fishing.
3. Bite: server schedules bite after random wait; bobber dip/splash/sound cue; catch window generous for mobile/ping.
4. Minigame: timing bar or reel sequence; difficulty scales with rarity, failure loses fish not rod beyond stated bait cost.
5. Result roll on server at catch: weighted table by zone/rod/bait; grant fish with weight/size variant if collection matters.
6. Collection/sell: species index, sell by rarity/weight, display/aquarium if scope allows; save collection.
7. Progression: rods unlock zones/faster bites/luck; bait consumption as stated, prices server-validated.
8. Anti-idle: require active catch input, vary bite timing, cap unattended rewards by design.
9. Feedback: splash, reel sound, catch reveal with rarity/size; skippable for repeat commons.

### Server bite schedule (sketch)

```luau
local function startCast(player, zone)
  if fishingState[player] then return end
  local biteAt = os.time() + math.random(3, 10)
  fishingState[player] = {zone = zone, biteAt = biteAt}
  -- client cue near biteAt; server validates catch window
end
```

## Quality checks

- [ ] Fish result/rarity rolled on server
- [ ] Catch window fair on mobile and normal ping
- [ ] Zone/rod/bait requirements cannot be bypassed
- [ ] Collection/currency save correctly after catch/sell
- [ ] Bait consumption matches UI description
- [ ] Legendary rare but attainable; commons rewarding

## Pitfalls

- Client rolling rarity or sending fish id to grant
- Bite cue only visual or only audio, not both
- Catch window so tight lag makes rares impossible
- Fishing on land, water check missing
- Auto-clicker farming with zero active input
- Bait/fish price loop printing money

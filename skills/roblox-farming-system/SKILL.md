---
name: roblox-farming-system
description: Build a farming system for your own Roblox Studio game with plots, growth stages, watering, and harvesting.
---

# Roblox Farming System

Farming is timers, plots, and satisfying harvest loops. Track growth by server timestamps so crops progress fairly online and offline.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding crops, plots, watering, fertilizer, or seasons
- Implementing growth stages, harvest yields, and crop selling
- Saving farm state across sessions

## Workflow

1. Crop data: id, seed cost, grow time, stage visuals, yield range, sell price, water needs, season.
2. Plot model: fixed grid per player/base, states Empty/Growing/Ready; ownership/harvest rights on server.
3. Planting: client sends plotId + seedId; server validates ownership, empty, seed count, records plantedAt = os.time().
4. Growth: stage from elapsed server time, not per-plot loops; update visuals on interval/nearby; offline growth by design, stated in UI.
5. Watering/fertilizer: optional speed/yield modifiers with expiry; avoid chores forcing login every few minutes.
6. Harvest: server validates Ready, rolls yield, grants, resets plot; prevent double-harvest spam/two players.
7. Visuals: stage models/scales, ready indicator, watered soil color; low per-plot instance count.
8. Persistence: save {cropId, plantedAt, modifiers} compactly; recompute stage on load.
9. Economy: seed vs yield vs grow time; long crops pay per harvest, short crops per active minute, both viable.

### Stage from timestamp (sketch)

```luau
local function cropStage(plot, def)
  local elapsed = os.time() - plot.plantedAt
  local progress = math.clamp(elapsed / def.growTime, 0, 1)
  return progress, progress >= 1
end
```

## Quality checks

- [ ] Growth by server timestamps, survives rejoin/offline as designed
- [ ] Double-harvest and harvesting others' plots impossible
- [ ] Ready state obvious without opening menu
- [ ] Plot data saves compactly, reloads correctly
- [ ] No single strictly-best crop at all times
- [ ] Watering is bonus, not punishing chore

## Pitfalls

- Per-plot while loops ticking every second
- Client telling server crop ready or yield rolled
- Crops dying offline without clear warning
- Seed cost above expected yield value
- Granting items before resetting plot state
- Stage visuals desynced from local client time

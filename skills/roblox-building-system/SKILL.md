---
name: roblox-building-system
description: Build a player building system for your own Roblox Studio game with placement, snapping, and save/load.
---

# Roblox Building System

Building systems need a forgiving ghost preview, strict server validation, and a save format storing data, not parts.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding base building, plot building, or creative placement
- Implementing grid snapping, rotation, delete, and materials
- Saving player builds in DataStore within limits

## Workflow

1. Catalog: id, footprint, cost/materials, category, max count; templates in ServerStorage, previews on client.
2. Permission model: who builds where (own plot/party/public), bounds, height limit; server checks every placement.
3. Client ghost: raycast to surface, snap position to grid (2/4 studs), rotation to 15/45/90 degrees, green/red validity color.
4. Placement intent: itemId, position, rotation; server re-validates bounds, overlap (GetPartBoundsInBox), cost, count, cooldown before placing/charging.
5. Edit tools: move, rotate, delete (refund rules), paint/material; each server-validated, delete only own/party pieces.
6. Save format: array {id,x,y,z,rotY,color} relative to plot origin, rounded numbers; cap pieces to DataStore limits.
7. Load: server rebuilds, validates each piece, skips invalid entries instead of failing whole build.
8. Performance: anchored parts, Attributes + central systems not per-piece scripts, collision/query only as needed.
9. Abuse prevention: rate limit, no building in others' spawn/doorways, clear/report tools, filter sign text.

### Grid snap (sketch)

```luau
local function snap(pos, grid)
  return Vector3.new(math.round(pos.X/grid)*grid, pos.Y, math.round(pos.Z/grid)*grid)
end
-- server: reject if GetPartBoundsInBox finds existing build pieces
```

## Quality checks

- [ ] Ghost matches final placement position/rotation exactly
- [ ] Server rejects out-of-bounds/overlapping/unaffordable placements
- [ ] Build saves/reloads identically incl. rotation and color
- [ ] Piece count/DataStore size capped with clear messaging
- [ ] Delete/move only on pieces player may edit
- [ ] Building works with touch, not only mouse

## Pitfalls

- Trusting client position without bounds/overlap validation
- Saving Models/CFrames as strings blowing DataStore limits
- Per-piece scripts lagging at hundreds of pieces
- No rate limit, placement spam lags server
- Grid snap on client but not server
- Unfiltered sign text/decals violating policy

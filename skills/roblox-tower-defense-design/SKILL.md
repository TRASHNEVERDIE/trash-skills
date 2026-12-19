---
name: roblox-tower-defense-design
description: Design a balanced tower defense game for your own Roblox Studio experience with paths, waves, towers, and economy.
---

# Roblox Tower Defense Design

Tower defense lives or dies on readable paths, fair wave pacing, and towers that each solve a different problem. Build the loop server-authoritatively so currency, damage, and wave state cannot be spoofed by a client.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Starting a tower defense mode or map in your own game
- Balancing towers, enemies, waves, or placement rules
- Adding co-op, endless mode, or boss waves

## Workflow

1. Sketch the map first: one clear enemy path (Waypoints folder of Parts), buildable zones, base health, and camera sightlines; avoid paths that cross build areas ambiguously.
2. Define data tables in a ModuleScript: Towers (cost, range, fireRate, damage, targeting, upgrades), Enemies (health, speed, reward, armor/resist), Waves (composition, spawn interval, scaling).
3. Implement server wave controller: state machine Lobby -> Intermission -> Wave -> Victory/Defeat; spawn enemies on server, move them along waypoints with Humanoid:MoveTo or CFrame interpolation for non-humanoid rigs.
4. Placement: client shows ghost + range ring; client sends RemoteEvent with towerId and position; server validates zone, spacing, currency, and max towers before cloning from ServerStorage.
5. Targeting on server: each tower ticks at fireRate, picks target by mode (First = highest waypoint progress, Strong, Close), checks range, applies damage, spawns a replicated tracer/projectile visual.
6. Economy: starting cash, kill reward, wave-clear bonus, interest or sell refund (e.g. 70%); tune so a player can afford a meaningful choice every 1-2 waves, not every wave.
7. Upgrades: 2-3 tiers per tower that change behavior (splash, slow, pierce) not only +damage; store upgrade level as an Attribute on the tower model.
8. Boss and special enemies: slow/armored, fast swarm, shielded, healer; telegraph with distinct silhouette, health bar, and sound so players react before losing lives.
9. Playtest with a spreadsheet mindset: log wave reached, leaks, cash at wave end; if one tower clears everything, nerf its coverage or buff counters rather than buffing all enemies.

### Server placement validation (sketch)

```luau
-- ServerScriptService/TowerService.server.luau
local function canPlace(player, towerId, pos)
  local def = TowerDefs[towerId]; if not def then return false end
  if playerCash[player] < def.cost then return false end
  if not insideBuildZone(pos) then return false end
  for _, t in ipairs(placedTowers) do
    if (t.PrimaryPart.Position - pos).Magnitude < 6 then return false end
  end
  return true
end
```

## Quality checks

- [ ] A new player understands path, lives, cash, and first tower within 30 seconds
- [ ] No tower is strictly best: each has a counter enemy or map situation
- [ ] Wave 1 is winnable with starting cash; first leak is recoverable
- [ ] Placement, cash, damage, and wave state are decided on the server
- [ ] Performance holds with max enemies + towers (throttled targeting ticks)
- [ ] Sell, upgrade, and targeting mode work and replicate to other players

## Pitfalls

- Letting the client set damage, cash, or enemy health via RemoteEvent arguments
- Enemies using client-owned physics so they rubber-band or get flung
- Range rings that lie: visual radius differs from server range check
- Wave scaling that is only +health, making late game a sponge check
- Pathfinding every enemy individually when fixed waypoints are cheaper
- Forgetting mobile: placement tap targets and UI buttons too small

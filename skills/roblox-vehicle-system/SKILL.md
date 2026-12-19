---
name: roblox-vehicle-system
description: Build drivable vehicles for your own Roblox Studio game with seats, physics, spawning, and ownership checks.
---

# Roblox Vehicle System

Vehicles combine physics, networking, and ownership. Give driver network ownership for responsiveness, validate spawning/damage/rewards on server.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding cars, boats, planes, or mounts to your own game
- Fixing flipping, jitter, seat, or despawn problems
- Implementing vehicle shops, colors, and upgrades

## Workflow

1. Physics approach: VehicleSeat + wheels for simple cars, constraint rig (HingeConstraint motors, suspension) for better handling; prototype one chassis well.
2. Model: PrimaryPart/chassis, WeldConstraint body, collision groups, mass via CustomPhysicalProperties.
3. Input: VehicleSeat Throttle/Steer or custom intent; driver gets network ownership (SetNetworkOwner) for responsive physics.
4. Enter/exit: ProximityPrompt/seat, lock to owner/party if needed, eject on death/despawn, server-check occupancy.
5. Spawning: server validates ownership, pad clear, one active vehicle per player, cooldown; despawn old before new.
6. Handling: top speed, acceleration, steering vs speed, brake/reverse, drift/grip; test slopes, curbs, mobile controls.
7. Damage: server-tracked health, smoke/fire thresholds, repair cost; avoid physics explosions from overlapping parts.
8. Customization: color/wheels/engine tiers saved per player, applied on spawn from server data, prices server-validated.
9. Recovery: flip/reset with cooldown, despawn abandoned vehicles, spawn protection from crushing.

### Spawn validation (server sketch)

```luau
local function spawnVehicle(player, vehicleId)
  if not ownsVehicle(player, vehicleId) then return end
  if activeVehicle[player] then activeVehicle[player]:Destroy() end
  local model = VehicleTemplates[vehicleId]:Clone()
  model:PivotTo(spawnPad.CFrame + Vector3.new(0, 3, 0))
  model.Parent = workspace.Vehicles
  activeVehicle[player] = model
end
```

## Quality checks

- [ ] Driver responsive; passengers do not jitter excessively
- [ ] Only owners spawn/drive locked vehicles; one active per player
- [ ] Flip/reset always recovers vehicle
- [ ] No explosion/fling/clipping at spawn
- [ ] Upgrades/colors persist, prices server-validated
- [ ] Mobile driving controls usable, not just keyboard

## Pitfalls

- Unwelded parts falling apart or exploding
- Client spawning any vehicle id without ownership check
- Network ownership on server, laggy rubber-band driving
- Top speed tunneling through walls/checkpoints
- Abandoned vehicles accumulating, physics collapses
- Seat prompts letting strangers steal/eject driver

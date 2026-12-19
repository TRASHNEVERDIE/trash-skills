---
name: roblox-day-night-cycle
description: Implement a day-night cycle for your own Roblox Studio game with sun, moon, lighting, and time-based events.
---

# Roblox Day Night Cycle

A day-night cycle is a clock, a lighting rig, and an event schedule. Keep time authoritative on server and smooth on client.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding day/night, sunrise/sunset, or time-based spawns/events
- Syncing Lighting.ClockTime across players
- Balancing night visibility and performance

## Workflow

1. Decide cycle length: full day in 10-20 real minutes, night shorter if harder; define dawn/dusk events.
2. Server clock: advance Lighting.ClockTime at fixed rate; clients may smooth locally, server decides event times.
3. Lighting keyframes per phase: ClockTime, Brightness, Ambient, OutdoorAmbient, FogColor, Atmosphere, sky; lerp, do not snap.
4. Sun/moon: SunPosition follows ClockTime with Sky; test noon and midnight, stars/moon included.
5. Schedule: shops open/close, NPCs sleep, monsters at night, crops by day; trigger from server phase changes only.
6. Night visibility: moonlight ambient floor, player lights, lit paths/windows; test at default brightness.
7. UI: clock or sun/moon icon with phase and time to dawn/dusk if players plan around it.
8. Performance: dawn/dusk shadow angles cost; test Lighting Technology (ShadowMap vs Future) on low-end devices.
9. Persistence: save world time only if continuity needed; otherwise start servers at pleasant morning.

### Server clock + phase events (sketch)

```luau
local DAY_LENGTH = 12 * 60
local lastPhase = nil
while true do
  Lighting.ClockTime = (Lighting.ClockTime + 24 / DAY_LENGTH) % 24
  local phase = (Lighting.ClockTime >= 6 and Lighting.ClockTime < 18) and 'Day' or 'Night'
  if phase ~= lastPhase then lastPhase = phase; onPhaseChanged(phase) end
  task.wait(1)
end
```

## Quality checks

- [ ] All players share time of day and phase events
- [ ] Dawn/dusk smooth, not lighting pops
- [ ] Night playable at default brightness with intended lights
- [ ] Time-based spawns trigger once per phase change
- [ ] Cycle fits session: players see meaningful change
- [ ] Clock UI matches actual phase

## Pitfalls

- Each client advancing own clock and drifting apart
- Pitch-black night forcing brightness exploits/quitting
- Triggering night spawns every second while night
- Cycle so fast it flickers or so slow night never comes
- Fog/Atmosphere colors mismatched at sunset
- Saving ClockTime per player instead of per world

---
name: roblox-weather-system
description: Build a weather system for your own Roblox Studio game with rain, fog, storms, and gameplay effects.
---

# Roblox Weather System

Weather should change mood and decisions without destroying visibility or performance. Sync state from server, render effects on client.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Adding rain, snow, fog, storms, or seasons to your own game
- Syncing weather across players and tying it to gameplay
- Keeping weather effects performant on mobile

## Workflow

1. Define states: Clear, Cloudy, Rain, Storm, Snow, Fog; each with Lighting values, Atmosphere, sound, particles, gameplay modifiers.
2. Server schedule: state machine with duration ranges and transition time; replicate state + end time via Attribute/RemoteEvent.
3. Client renders: tween Lighting/Atmosphere over transition, fade ambient sound, rain/snow particles around camera (local, not server parts).
4. Particle budget: one emitter box following camera, rate scaled by quality; reduce/disable on low graphics.
5. Gameplay hooks: wet surfaces, storm lightning + thunder delay, fog reducing NPC detection, rain watering crops; modest and communicated.
6. Lightning: server schedules strike, clients flash + thunder; no random player damage without telegraphed mechanic.
7. Interiors: reduce rain sound/particles indoors via zone/roof raycast on client; design interiors with local lights.
8. Settings: reduced weather effects and reduced flash options for performance/accessibility.
9. Test transitions day/night, indoors/outdoors, phone-sized screen.

### Server weather state (sketch)

```luau
local states = {'Clear','Cloudy','Rain','Storm','Fog'}
local function setWeather(name, duration)
  workspace:SetAttribute('Weather', name)
  workspace:SetAttribute('WeatherEndsAt', os.time() + duration)
end
-- clients listen and tween local Lighting/particles
```

## Quality checks

- [ ] All players see same weather state at roughly same time
- [ ] Transitions gradual: no instant fog/lighting pop
- [ ] Rain/snow particles local to each client and budgeted
- [ ] Gameplay effects modest, telegraphed, server-decided
- [ ] Reduced-effects/flash setting exists
- [ ] No rain through roofs visually or audibly indoors

## Pitfalls

- Server-spawned rain parts replicated to everyone
- Fog so dense game is unplayable, especially mobile
- Lightning flashes with no accessibility option
- Weather changing every 20 seconds with no transition
- Client deciding weather/modifiers per player
- Silent rain or thunder louder than gameplay cues

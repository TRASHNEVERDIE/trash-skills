---
name: roblox-performance-optimization
description: Improve FPS in your own Roblox game by managing part counts, streaming, and mobile performance.
---

# Roblox Performance Optimization

## When to use

- Players on phones report lag, heat, or crashes.
- Your map grew and frame rate dropped everywhere.
- Server frame time spikes when many players gather.
- You are preparing a launch and want headroom.

## Where lag comes from

- Too many parts, especially unanchored or transparent ones.
- Heavy scripts running every frame or for every player.
- Large textures, many lights, and dense particles.
- Physics assemblies and pathfinding at scale.

## Workflow

1. Measure first: use Studio stats, microprofiler, and a real low-end device if possible.
2. Note baseline FPS, memory, part count, and server frame time.
3. Anchor static geometry and merge decorative parts where sensible.
4. Replace repeated detailed models with simpler versions at distance.
5. Enable streaming and set sensible streaming radius for your map size.
6. Reduce transparent parts and overlapping glass; transparency is expensive.
7. Limit dynamic lights and shadows to hero areas.
8. Pool particles and effects; cap counts per player.
9. Audit scripts for RenderStepped and Heartbeat loops; throttle or event-drive them.
10. Cache lookups instead of searching the workspace repeatedly.
11. Despawn distant NPCs and physics props; respawn when players approach.
12. Compress textures and reuse materials instead of unique decals everywhere.
13. Test with a full server simulation, not an empty place.
14. Compare before and after numbers; keep changes that measurably help.
15. Add graphics settings guidance in game for struggling players.

## Mobile reality

- Many Indonesian players use budget Android phones; design for them.
- Touch UI, small screens, and heat throttling are part of performance.
- A game that runs smoothly beats a prettier game that crashes.
- Test after ten minutes of play, not only the first minute.

## Quality checks

- [ ] FPS measured on low-end settings, not only your PC.
- [ ] Part and light counts known and budgeted.
- [ ] No per-frame loops doing heavy work.
- [ ] Streaming tested by teleporting across the map.
- [ ] Full-server performance verified before launch.

## Pitfalls

- Optimizing by guesswork without measuring.
- Deleting visual identity instead of simplifying smartly.
- Hundreds of unanchored decorative parts.
- Scripts that clone effects without cleanup.
- Assuming Studio performance equals live mobile performance.

---
name: roblox-procedural-generation
description: Generate levels, maps, or loot procedurally in your own Roblox Studio game with seeds and validation.
---

# Roblox Procedural Generation

Procedural generation needs a seed, constraints, and a validator. Generate on the server, guarantee completability, keep part counts budgeted.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Generating dungeons, islands, tracks, or loot in your own game
- Using seeds so players can share or replay a layout
- Avoiding impossible, laggy, or repetitive generated content

## Workflow

1. Define contract: inputs (seed, size, difficulty), outputs (layout data), guarantees (spawn, exit, reachable objectives).
2. Seeded RNG: Random.new(seed) on server; same seed = same layout for replays, dailies, bug reports.
3. Generate data first, build parts second: grid/graph/heightmap tables, then instantiate from templates.
4. Algorithms: grid rooms + corridors (dungeons), cellular automata (caves), math.noise (terrain), weighted tables (loot/enemies).
5. Validate before spawning players: flood-fill reachability spawn->exit/objectives, no overlapping critical objects; regenerate next seed on failure.
6. Difficulty scaling: enemy/trap/loot as functions of depth/level, capped so late levels stay fair.
7. Performance: cap instances, reuse templates, CanCollide/CanQuery only where needed, stream/delete far sections if large.
8. Replication: generate on server so all players share world; send seed/summary to clients only for UI/minimap.
9. Playtest many seeds automatically: log generation time, failure rate, path length; fix degenerate seed ranges.

### Seeded generation + reachability (sketch)

```luau
local rng = Random.new(seed)
local grid = generateRooms(rng, width, height)
if not reachable(grid, spawnCell, exitCell) then
  return generate(seed + 1) -- with retry cap
end
buildFromGrid(grid)
```

## Quality checks

- [ ] Same seed produces same layout on server
- [ ] Every level passes reachability validation before play
- [ ] Instance count and generation time capped and measured
- [ ] Difficulty scales by parameters, not RNG hope
- [ ] Spawn/exit never blocked, buried, or overlapping
- [ ] Bad seeds logged and reproducible for debugging

## Pitfalls

- math.random without seed, bugs not reproducible
- Generating on each client, different map per player
- No validator, some seeds impossible to complete
- Thousands of parts with collision/query enabled
- Loot/enemy weights never sanity-checked
- Regenerating forever with no retry cap/fallback

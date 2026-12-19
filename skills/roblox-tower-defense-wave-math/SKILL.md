---
name: roblox-tower-defense-wave-math
description: Balance tower defense waves with enemy budgets, scaling curves, and leak pressure.
---

# Roblox Tower Defense Wave Math

Balance tower defense waves with enemy budgets, scaling curves, and leak pressure.

## When to use

Use wave math when hand-authoring every wave stops scaling past the early game.

- Endless modes with escalating composition.
- Boss waves at fixed intervals.
- Difficulty tiers reusing the same maps.

## Workflow

1. Assign each enemy a threat cost based on health, speed, and abilities.
2. Give each wave a budget growing by a curve, e.g. 12 percent per wave.
3. Spend budget on composition rules: swarms early, armor later, flyers gated.
4. Scale health separately from count so towers feel progression.
5. Insert breather waves after spikes to let players rebuild.
6. Playtest with a reference defense and record leaks per wave.
7. Tune rewards so income roughly tracks budget growth.
8. Cap simultaneous enemies for performance; queue spawns.

## Quality checks

- A reference defense leaks gradually, not all at once.
- Each enemy type appears when counters exist.
- Income lets players adapt without snowballing.
- Wave 50 remains performant on low-end devices.

## Pitfalls

- Pure health scaling makes early towers useless and boring.
- Budget spikes without warning feel unfair; telegraph special waves.
- Reward inflation breaks tower pricing within a few waves.
- Ignoring path length differences breaks balance per map.

## Server authority

Wave composition and rewards are generated server-side; clients only display incoming previews.

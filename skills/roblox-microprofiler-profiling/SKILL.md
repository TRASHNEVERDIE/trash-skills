---
name: roblox-microprofiler-profiling
description: Find frame-time spikes with the MicroProfiler and targeted instrumentation.
---

# Roblox Microprofiler Profiling

Find frame-time spikes with the MicroProfiler and targeted instrumentation.

## When to use

Use profiling when the game hitches and guessing at causes wastes days.

- Periodic spikes during combat or spawning.
- Server lag with many players or NPCs.
- Client stutter on low-end devices.

## Workflow

1. Reproduce the hitch reliably before profiling.
2. Open MicroProfiler and capture during the worst moment.
3. Read the longest bars first; note script and physics categories.
4. Add debug.profilebegin and profileend labels around suspect systems.
5. Fix the top cost, then re-profile; do not optimize everything at once.
6. Check server and client separately; they bottleneck differently.
7. Watch memory growth over a long session for leaks.
8. Record before and after numbers in your update notes.

## Quality checks

- The top frame cost is identified by name.
- Fixes show measured improvement in captures.
- No new spikes appear in regression playtests.
- Long sessions show stable memory.

## Pitfalls

- Profiling in an empty Studio place hides real costs.
- Micro-optimizing cold code wastes time.
- Averages hide spikes; look at worst frames.
- Physics and rendering costs need different fixes than scripts.

## Server authority

Profiling guides optimization; keep authoritative simulation on the server while cutting its cost.

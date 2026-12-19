---
name: unity-object-pooling-patterns
description: Reuse Unity GameObjects from pools to eliminate Instantiate and Destroy spikes in gameplay.
---

# Unity Object Pooling Patterns

Pooling trades a little memory for predictable frame times. It matters most for bullets, particles, enemies, and damage numbers spawned many times per second.

## When to use

- Profiler shows Instantiate/Destroy spikes during combat
- Projectiles, shells, or hit effects spawn every frame
- Mobile build stutters when waves of enemies appear

## Workflow

1. **Profile before pooling**
   Capture a busy fight in the Profiler and note GC Alloc and Instantiate calls; pool only types spawned more than a few times per second.

2. **Define a pool contract**
   Give pooled objects OnSpawn and OnDespawn methods that reset health, velocity, timers, trails, and event subscriptions.

3. **Prewarm to peak load**
   Instantiate the expected peak count at scene load behind a loading screen, not lazily during the first boss fight.

4. **Use a stack per prefab**
   Store inactive objects in a Stack or Queue keyed by prefab; SetActive(false) on return and reparent to a pool root.

5. **Guard double-release**
   Track an in-pool flag so a bullet hitting two colliders in one frame cannot be returned twice and handed out twice.

6. **Cap and log overflow**
   Set a max size; when exceeded, either grow with a warning or recycle the oldest object, and log which prefab overflowed.

## Quality checks

- No GC spikes from spawning in a 60-second combat capture
- Reused enemy has full health, cleared status effects, and no leftover velocity
- Pool size stabilizes instead of growing every wave
- Scene unload destroys pools cleanly with no missing-reference errors

## Pitfalls

- Forgetting to unsubscribe events, so reused objects fire handlers multiple times
- Leaving TrailRenderer points from the previous life as a streak across the screen
- Pooling everything, including rare UI panels, adding complexity for no gain
- Returning objects to the pool while coroutines on them are still running

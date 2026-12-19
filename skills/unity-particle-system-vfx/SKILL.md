---
name: unity-particle-system-vfx
description: Build readable, performant Unity Particle System effects for hits, spells, and environment ambience.
---

# Unity Particle System Vfx

Good VFX reads in 100 milliseconds and costs almost nothing. Shape, lifetime, and sorting usually matter more than particle count.

## When to use

- Hit sparks or spell effects look muddy or invisible in combat
- Effects tank frame rate on mobile GPUs
- Ambient dust, rain, or fire needs to run constantly

## Workflow

1. **Start from the read**
   Decide what the player must understand: impact point, damage type, or danger area; size and color serve that first.

2. **Shape the emission**
   Use cone or sphere emitters with velocity over lifetime so bursts expand then settle; avoid uniform random spheres for directional hits.

3. **Layer core, glow, and debris**
   Combine a bright short core, a soft additive glow, and a few gravity-affected debris particles with different lifetimes.

4. **Fix sorting early**
   Set sorting layer and order relative to sprites and UI, and test against bright and dark backgrounds, not just the editor grid.

5. **Budget particles and overdraw**
   Cap max particles, shrink large transparent quads, and prefer fewer big soft particles over hundreds of tiny ones.

6. **Pool and stop cleanly**
   Reuse effect objects, use Stop with clear or stop-emitting behavior intentionally, and never Destroy mid-burst.

## Quality checks

- Effect is identifiable in a screenshot taken 0.1 s after triggering
- Ten simultaneous effects hold target frame rate on the weakest device
- No square edges visible on soft particles against sky or fog
- Effect ends without popping particles out of existence

## Pitfalls

- Additive blending everywhere, washing out to white in bright scenes
- Simulation space set to local so trails follow the emitter unnaturally
- Lifetime longer than the gameplay event it represents
- Testing only in Scene view zoomed in, never at gameplay camera distance

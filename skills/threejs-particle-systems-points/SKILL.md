---
name: threejs-particle-systems-points
description: Build GPU particle systems in Three.js with Points, custom shaders, and soft round sprites.
---

# Threejs Particle Systems Points

Points with a custom shader give thousands of particles for one draw call. Size attenuation, soft
edges, and additive blending decide if it looks like magic or confetti.

## When to use

- Stars, dust, snow, rain, embers
- Magic effects and celebrations
- Data point clouds
- Ambient atmosphere in hero scenes

## Workflow

1. Store positions in a BufferAttribute; add per-particle size, color, and seed attributes.
2. Vertex shader: gl_PointSize from size attribute divided by depth for attenuation.
3. Fragment shader: circular mask via gl_PointCoord distance, soft edge with smoothstep.
4. Animate in shader with time uniform and seed-based motion; avoid CPU position updates.
5. Additive blending with depthWrite false for glow; normal blending for snow/dust.
6. Sort or accept artifacts: transparent points do not depth-sort per particle.
7. Cap pixel ratio influence on point size for retina consistency.
8. Respawn logic in shader via mod(time*speed+seed, lifetime) for endless systems.
9. Texture sprite variant: sample a soft dot/flake texture instead of procedural circle.
10. Scale particle count by device tier; fill rate is the real limit.

## Quality checks

- Particles round and soft, no square sprites
- Size consistent across resolutions
- Motion varied by seed, no synchronized pulsing
- Blending matches mood, no blown whites
- Frame rate holds at full count
- Particles fade at life start/end

## Pitfalls

- Square points from missing fragment mask
- CPU updating 50k positions per frame
- Additive over bright background invisible
- depthWrite on transparent points: halo artifacts
- Point size ignoring pixel ratio
- Uniform motion looking like a screensaver grid

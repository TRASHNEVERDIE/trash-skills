---
name: houdini-pyro-fire-simulation
description: Simulate fire and smoke in Houdini Pyro with sourcing, shaping, and render-ready shading.
---

# Houdini Pyro Fire Simulation

Pyro quality comes from source design and shaping forces: buoyancy, disturbance, and shredding turn
a blob of smoke into fire with structure.

## When to use

- Film/game VFX fire and explosions
- Product and logo fire elements
- Stylized smoke for motion graphics
- Environment ambience: chimneys, torches

## Workflow

1. Design source geometry/attributes: fuel, temperature, density painted where fire originates.
2. Set voxel size by shot scale; start coarse for timing, refine for detail.
3. Tune buoyancy and burn rate so flames rise and consume fuel at believable speed.
4. Add shaping: disturbance for breakup, shredding for wispy edges, turbulence for roll.
5. Use wind/drag forces and colliders so fire interacts with environment.
6. Cache sim (bgeo/vdb) with versioning; review flipbook before shading.
7. Shade volume: blackbody/fire color ramp by temperature, density for smoke opacity.
8. Render with motion blur and enough volume samples to avoid banding.
9. Composite additively over plate with glow; check against dark and bright backgrounds.
10. Keep a low-res proxy cache for layout and timing approvals.

## Quality checks

- Flame structure has breakup, not smooth blob
- Timing/scale matches reference
- Collisions respected, no leaking through walls
- Shading ramp reads hot core to smoke
- Cache versioned and reproducible
- Composite integrates with plate lighting

## Pitfalls

- Voxel size too coarse: Minecraft fire
- Fuel everywhere: explosion instead of flame
- No shaping forces: laminar candle blob
- Shading before sim timing approval
- Volume step size causing banding
- Scale wrong: fire behaves like gas leak or bonfire incorrectly

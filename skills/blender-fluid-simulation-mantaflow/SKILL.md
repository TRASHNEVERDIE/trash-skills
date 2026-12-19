---
name: blender-fluid-simulation-mantaflow
description: Simulate liquid and smoke in Blender Mantaflow with domain resolution, inflow, and cache discipline.
---

# Blender Fluid Simulation Mantaflow

Fluid sims reward planning: domain size and resolution decide cost, and cache management decides
whether you can iterate or restart from zero.

## When to use

- Pouring, splashing, flooding liquid shots
- Smoke, fire, and explosion elements
- Product shots with liquid interaction
- Stylized splashes for motion graphics

## Workflow

1. Size the domain tightly around the action; every empty voxel costs time and memory.
2. Set resolution by shot scale: 64 preview, 128-256 final depending on detail needed.
3. Choose liquid vs gas domain type; enable mesh generation for liquid surface.
4. Animate inflow velocity and use effector colliders with correct thickness for splashes.
5. Add viscosity for honey/oil, lower for water; surface tension smooths small droplets.
6. Use adaptive domain for gas to shrink the simulated volume around smoke.
7. Bake in stages: bake data, review, then bake mesh; keep cache on fast local disk.
8. Shade liquid with transmission/absorption volume; smoke with density-driven principled volume.
9. Render a playblast of the cache before final shading to check timing.
10. Version caches by folder name so a good sim is never overwritten.

## Quality checks

- Splash scale and timing match reference
- No leaks through colliders
- Surface mesh smooth, no voxel stair-stepping
- Cache plays identically after reopening file
- Render density not blown out to white
- Sim time acceptable for iteration count

## Pitfalls

- Domain far larger than the action
- Resolution raised before timing is approved
- Thin colliders leak at high velocity
- Overwriting the only good cache
- Shading before sim approval wastes hours
- Scale wrong: liquid behaves like syrup or gas

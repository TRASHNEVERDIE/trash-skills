---
name: roblox-drawcall-part-budgeting
description: Budget parts, unions, and draw calls so your game runs on low-end phones.
---

# Roblox Drawcall Part Budgeting

Budget parts, unions, and draw calls so your game runs on low-end phones.

## When to use

Use performance budgets when frame rate drops on mobile or older devices.

- City maps with thousands of decorative parts.
- Effects-heavy combat scenes.
- Games targeting younger players on weak hardware.

## Workflow

1. Set budgets: total parts, visible parts, and transparent parts per area.
2. Replace repeated detail with textures or decals where possible.
3. Use meshes for complex shapes instead of many unioned parts.
4. Disable shadows and collision on pure decoration.
5. Pool frequently spawned effects instead of creating instances.
6. Profile with the performance stats and microprofiler on device.
7. Cull or stream distant detail by distance.
8. Re-check budgets after every map update.

## Quality checks

- Frame rate holds target on a low-end test device.
- Part counts per area stay within budget.
- No single effect spawn spikes frame time.
- Visual quality survives the optimizations.

## Pitfalls

- Unions can cost more than the parts they replaced.
- Transparent parts are especially expensive; minimize overlap.
- Optimizing blind without profiling wastes effort.
- PC-only testing hides mobile problems.

## Server authority

Performance work is client presentation; never move authority to clients for speed.

---
name: blender-geometry-nodes-scatter
description: Scatter instanced props, foliage, or debris procedurally with Geometry Nodes density, masks, and random transforms.
---

# Blender Geometry Nodes Scatter

Geometry Nodes scattering keeps placement editable: change density or a mask and thousands of
instances update without manual work. The craft is controlling distribution so it reads natural, not
uniformly random.

## When to use

- Populating terrain with rocks, grass clumps, trees, or rubble
- City dressing: lamps, crates, signs repeated along streets
- Any placement you may need to art-direct later via masks
- Dressing sets where layout changes are expected late

## Workflow

1. Prepare 3-6 source variants with origin at ground contact point and applied scale; keep them in a collection for Instance on Points pick-instance.
2. Start with Distribute Points on Faces on the ground mesh; use Poisson Disk when instances must not overlap, Random when clumping is welcome.
3. Drive density with a painted weight map multiplied into the Density input, so paths and clearings stay empty.
4. Randomize rotation around Z with a Random Value node; keep X/Y tilt under 5 degrees unless the asset is fallen debris.
5. Scale instances with a noise texture through Map Range (0.7-1.3) so size correlates in patches, not per-instance salt-and-pepper.
6. Align instances to the surface normal via Align Euler to Vector for slopes; blend toward world Z on steep cliffs.
7. Delete points where slope is too steep by comparing normal Z with a Greater Than node.
8. Realize instances only at export; keep them instanced so viewport and render memory stay low.
9. Expose density, seed, and scale range as modifier inputs so art direction needs no node-tree diving.
10. Bake a low-density preview for layout approval before raising counts for final render.

## Quality checks

- No instances floating above or sunk into slopes
- Density mask edges feathered, no hard cutoff line
- Variants evenly distributed, no obvious hero repeat
- Seed change reshuffles without breaking masks
- Render memory acceptable with instances unrealized
- Clearings and paths remain readable

## Pitfalls

- Origin not at base: every instance floats or sinks equally
- Uncorrelated random scale looks noisy at distance
- Unapplied source transforms skew instance scale
- Realizing instances early makes the file huge and slow
- Poisson radius too large yields zero points
- Uniform density everywhere reads as a video-game lawn

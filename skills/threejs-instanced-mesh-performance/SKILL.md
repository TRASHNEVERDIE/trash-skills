---
name: threejs-instanced-mesh-performance
description: Render thousands of repeated objects in Three.js with InstancedMesh, per-instance color, and frustum-culling strategy.
---

# Threejs Instanced Mesh Performance

Instancing turns thousands of draw calls into one. The work is managing matrices, updates, and
culling so the GPU win is not lost to CPU churn.

## When to use

- Forests, crowds, particle-like props, city blocks
- Product configurators with repeated parts
- Data visualization with many markers
- Games with bullets, debris, pickups

## Workflow

1. Use one geometry + one material per InstancedMesh; split by material variant, not per object.
2. Compose matrices with a dummy Object3D, write into setMatrixAt, flag instanceMatrix.needsUpdate once.
3. Use setColorAt for per-instance tint instead of separate materials.
4. For mostly-static sets, set usage to StaticDrawUsage; dynamic sets get DynamicDrawUsage and partial updates.
5. Remember the whole InstancedMesh culls as one bounds: compute a generous bounding sphere or disable frustumCulled.
6. Sort or partition huge sets into spatial chunks so off-screen chunks can cull.
7. Animate via shader (instance attribute + time uniform) when CPU matrix updates bottleneck.
8. Pick instances via raycast instanceId; map id back to your data record.
9. Cap count to actual need; draw range via mesh.count for pooled objects.
10. Profile draw calls and frame time before/after in the renderer info.

## Quality checks

- Draw calls near one per instanced set
- No per-frame full buffer re-upload for static sets
- Off-screen behavior correct, no disappearing chunks
- Picking returns correct instance data
- Colors vary per instance as designed
- 60fps on target device with full count

## Pitfalls

- Creating a Mesh per object out of habit
- needsUpdate every frame on huge buffers
- Frustum culling hiding instances at screen edge
- Different materials forcing many instanced meshes
- Matrix compose allocations inside the loop
- Count set higher than initialized matrices, garbage transforms

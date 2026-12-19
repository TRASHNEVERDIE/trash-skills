---
name: blender-retopology-for-animation
description: Rebuild clean quad topology over a sculpt so it deforms well at joints and subdivides predictably.
---

# Blender Retopology For Animation

Retopology is drawing the deformation map: loops must follow muscle flow and ring every joint that
bends. Density goes where movement happens, not where detail sits.

## When to use

- Sculpted characters headed for rigging and animation
- Scan data needing a clean, light mesh
- Hero props needing subdivision without pinching
- Any sculpt that must survive facial close-ups

## Workflow

1. Decimate the sculpt into a locked reference; enable snap-to-face with a slight offset for the new mesh.
2. Block main loops first: eye rings, mouth ring, shoulder, elbow, wrist, hip, knee, ankle, spine center line.
3. Keep quads on deforming areas; triangles only in flat static regions like the skull top.
4. Add extra loops on the compression side of elbows/knees, spread loops on the stretch side.
5. Use Poly Build strip extrusion, mirroring one half and welding the center seam last.
6. Match density to deformation: face and hands dense, torso moderate, back sparse.
7. Test early with subdivision plus a quick armature bend before finishing the body.
8. Relax vertices to even spacing while keeping loops aligned to anatomy.
9. Place 5-poles in flat areas, never on a joint crease or cheek highlight.
10. Finish manifold: consistent normals, merged vertices, ready for UVs.

## Quality checks

- Loops ring every bending joint and follow muscle flow
- Bend test shows no collapsing or candy-wrapper twist
- Subdivision preview smooth, no pinching at poles
- Quad-dominant and manifold, no interior faces
- Density gradient gradual, no abrupt jumps
- Eyelid and lip loops support blink and seal

## Pitfalls

- Copying sculpt density everywhere makes skinning unmanageable
- Spiral loops around limbs twist during deformation
- Triangles at joints dent when bent
- Retopologizing before the sculpt is final wastes the pass
- Forgetting mouth interior and eyelids until rigging
- Density spent on the back while hands starve

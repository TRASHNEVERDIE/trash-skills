---
name: blender-3d-modeling
description: Model clean, usable 3D objects in Blender with a beginner-to-intermediate workflow.
---

# Blender 3D Modeling

## When to use

- Building props, characters' accessories, rooms, or simple scenes.
- Turning a reference image or sketch into a 3D object.
- Preparing a model for rendering, animation, a game engine, or 3D print.
- Fixing a messy mesh that shades badly or breaks when subdivided.

## Setup habits

- Set the scene units to something real (meters or centimeters) and model
  at believable scale from the start.
- Save incrementally with versioned file names before risky operations.
- Learn a small core of shortcuts first: grab, rotate, scale, extrude,
  inset, bevel, loop cut, and toggling edit/object mode. Speed follows.
- Put reference images in the scene as image planes so proportions stay
  honest while you work.

## Workflow

### 1. Block out the big shapes

- Start with primitives: cubes, cylinders, spheres stretched into the
  main volumes. Ignore detail completely at this stage.
- Check the silhouette from front, side, and top. If the silhouette is
  wrong, detail will not save it.
- Use a mirror modifier for anything symmetric so you model one half.

### 2. Refine the form

- Add loop cuts where the shape needs to bend or hold an edge.
- Extrude faces for limbs, handles, rims, and openings.
- Use bevels on hard edges; real objects almost never have razor edges,
  and bevels catch light in a way that sells realism.
- Keep quads where surfaces will deform or subdivide; triangles are fine
  on flat, static areas but cause pinching on curved ones.

### 3. Add detail in passes

- Large detail first (panels, doors, main features), then medium
  (buttons, seams, bolts), then small (scratches belong in textures,
  not geometry).
- Model what the camera will actually see; hidden interior geometry is
  wasted effort unless the object opens or is seen from all sides.
- Separate objects for separate materials or moving parts; join only
  when there is a reason.

### 4. Clean the mesh

- Merge vertices by distance to remove accidental duplicates.
- Recalculate normals so faces point outward consistently; dark or
  inverted patches usually mean flipped normals.
- Apply scale and rotation before modifiers that depend on them, such as
  bevel and solidify, or their results will look uneven.
- Check for non-manifold edges if the model will be 3D printed or used
  in a simulation.

### 5. UV unwrap when texturing

- Mark seams where a real object would have them: hidden areas, natural
  breaks, material boundaries.
- Unwrap and check a checker texture for stretching; even squares mean
  even texture density.
- Give hero surfaces more UV space than background parts.

### 6. Organize and export

- Name objects and collections meaningfully; future you is a teammate.
- Set origins where the object should pivot, especially for doors,
  wheels, and anything animated.
- Export in the format the destination expects, and verify scale and
  orientation after importing on the other side.

## Quality checks

- [ ] Silhouette matches the reference from the main views.
- [ ] Normals are consistent and shading looks smooth where it should.
- [ ] No duplicate vertices, stray faces, or unapplied scale surprises.
- [ ] Edge flow supports subdivision or deformation where needed.
- [ ] Objects, materials, and collections have clear names.
- [ ] The file is saved with a version I can return to.

## Common pitfalls

- Adding detail before the proportions are right.
- Modeling everything as one mesh, making edits and materials painful.
- Forgetting to apply scale, then wondering why bevels are lopsided.
- Using subdivision on a mesh with triangles and n-gons in curved areas.
- Modeling at a wildly wrong scale and fighting lights and physics later.
- Saving over the only copy before a destructive operation.

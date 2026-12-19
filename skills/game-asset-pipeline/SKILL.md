---
name: game-asset-pipeline
description: Move models from creation tools into a game engine with correct scale, pivots, naming, and export formats.
---

# Game Asset Pipeline

Most asset pain is not modeling, it is handoff: wrong scale, pivot in the sky, textures
missing. A boring, consistent pipeline saves hours. Decide units, naming, and folders
once, then every asset follows the same road into the engine.

## When to use

- A Blender model must land correctly in Unity, Unreal, Godot, or Roblox.
- Props arrive giant, tiny, rotated, or floating above ground.
- A team or future-you needs predictable folders and names.
- Animations or materials break during export.
- You are building a small asset library to reuse across games.

## Setup and inputs

- Target engine decided, with its unit convention known (usually meters).
- Export format chosen: FBX for Unity/Unreal, glTF for Godot/web.
- Folder structure: source, exports, textures, and in-engine assets.
- Naming rule, for example `SM_Crate_01`, `SK_Hero`, `T_Crate_D`.
- A test scene in-engine with a human-scale reference capsule.

## Workflow

1. **Model at real scale.** Build in meters: a door about 2.1 m, a crate 0.6 m. Check with a reference figure before detailing.
2. **Set the pivot deliberately.** Props pivot at base center for placement; doors pivot at the hinge; weapons pivot at the grip.
3. **Apply transforms.** Apply location, rotation, and scale in Blender so the engine receives clean numbers, not hidden multipliers.
4. **Clean the mesh.** Remove loose vertices, fix flipped normals, and keep triangle counts suited to the platform.
5. **Name everything.** Objects, materials, bones, and animations get final names before export, not `Cube.017`.
6. **Export with fixed settings.** Save an export preset: selected objects only, correct forward/up axes, animations baked if needed.
7. **Import and verify.** Drop the asset beside the reference capsule; check scale, pivot, materials, and collision needs.
8. **Add engine-side setup.** Create prefabs/scenes, colliders, LODs if needed, and assign physics materials in-engine, not in Blender.
9. **Version the source.** Keep the .blend source with a version number; re-export from source instead of editing the engine copy.

## Worked example

A market stall for a village game: modeled at 3 m wide, pivot at ground center, canvas
and wood materials named, exported as FBX, imported next to a 1.8 m capsule, collider
added, saved as a prefab for reuse.

## Quality checks

- [ ] Asset stands at correct height beside a human reference.
- [ ] Pivot sits where placement and rotation make sense.
- [ ] Textures resolve after moving the project folder.
- [ ] Names are searchable and consistent across the library.
- [ ] Re-exporting an update does not break engine references.
- [ ] Triangle count and texture size fit the target platform.

## Pitfalls

- Eyeballing scale, then scaling in-engine per instance forever.
- Pivot at world origin far from the mesh, causing wild rotations.
- Editing the exported file instead of the source model.
- Exporting test lights, cameras, and backup meshes by accident.
- Different axis settings per asset, so half arrive lying down.
- No reference figure, so chairs end up taller than doors.

## Practice drill

Take three old models and run them through the pipeline: real scale, base pivot, clean
names, one export preset, verified in-engine beside a capsule. Note every fix you had to
make; that list is your checklist.

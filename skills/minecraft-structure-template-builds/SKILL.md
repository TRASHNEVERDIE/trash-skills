---
name: minecraft-structure-template-builds
description: Save and reuse Minecraft builds with structure blocks, templates, and data pack placement.
---

# Minecraft Structure Template Builds

Structure templates turn one good build into a reusable asset for villages, dungeons, and map making.

## When to use

- Same house, tower, or ruin must appear many times
- Build needs copying between worlds or servers
- Procedural placement via data packs or jigsaw blocks

## Workflow

1. **Build a clean original**
   Finish interiors, lighting, and loot tables in the master copy; every clone inherits its mistakes.

2. **Capture with structure blocks**
   Set bounding box corners, include entities only when intended, and name templates with a clear namespace.

3. **Save and export the file**
   Save the .nbt template, back it up outside the world folder, and version it like code.

4. **Place with rotation and integrity**
   Rotate variants, use integrity below 1.0 for ruins, and mirror sparingly to avoid broken stairs and doors.

5. **Wire jigsaw connections**
   For procedural structures, name jigsaw blocks consistently so streets connect to houses that fit.

6. **Test placement in fresh terrain**
   Generate in new chunks and check floating foundations, buried doors, and water flooding.

## Quality checks

- Template places identically in a new world
- Rotated variants keep doors, beds, and stairs functional
- Ruined versions look decayed, not randomly holed
- No stray entities or command blocks leak into clones

## Pitfalls

- Capturing a build with the player's dropped items inside
- Templates so large they exceed structure block limits
- Forgetting data pack folder structure for custom structures
- Integrity settings destroying the one chest that held the loot

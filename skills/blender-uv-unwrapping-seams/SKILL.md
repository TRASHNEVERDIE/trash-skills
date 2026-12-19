---
name: blender-uv-unwrapping-seams
description: Plan UV seams and pack islands so textures paint cleanly with even texel density and minimal stretching.
---

# Blender Uv Unwrapping Seams

UV layout decides whether painting is pleasant or painful. Hide seams where cameras rarely look,
keep texel density uniform, and give detail room to breathe.

## When to use

- Characters and props going to a texture painter
- Assets needing decals, text, or directional wear
- Baking normal/AO maps from high-poly to low-poly
- Trim-sheet and tiling-texture workflows

## Workflow

1. Apply scale first; non-uniform scale distorts UV area and texel density.
2. Mark seams at natural boundaries: under arms, inner legs, back of head, undersides, material changes.
3. Unwrap Angle Based for organic meshes, Conformal for hard-surface panels that must stay rectangular.
4. Straighten islands needing tiling or trim alignment with align/UV-squares tools.
5. Check a checker texture: squares square and similarly sized everywhere.
6. Scale islands by importance: face and hero detail get more space than backs and soles.
7. Pack with 4-8 px margin at final texture size to prevent mip bleeding.
8. Stack mirrored halves only when asymmetric detail is not needed.
9. Set UDIM tile or UV set names before exporting to the painter.
10. Export a UV snapshot as a painting guide archived with the asset.

## Quality checks

- Checker squares undistorted and consistent
- Seams hidden from primary camera angles
- No overlaps unless intentionally mirrored
- Padding sufficient at smallest mip in use
- Texel density uniform across visible surfaces
- Islands oriented consistently for painting

## Pitfalls

- Seams across face or chest centerline
- Zero-margin packing bleeds color at distance
- Unwrapping before final topology invalidates layout
- Stretching islands to fill space breaks painting
- Forgetting a lightmap UV set for game engines
- Tiny islands for hero detail look blurry up close

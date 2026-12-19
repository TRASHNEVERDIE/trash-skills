---
name: blender-lowpoly-style
description: Model charming low-poly scenes in Blender with flat shading, limited palettes, and readable silhouettes.
---

# Blender Low-Poly Style

Low-poly is a style choice, not a lack of skill. Few faces, flat shading, and a tight
color palette force you to decide what a shape really is. It renders fast, suits mobile
games, and looks deliberate when proportions are confident.

## When to use

- You want a cute diorama, island, room, or vehicle scene.
- Your laptop struggles with heavy geometry or long renders.
- A mobile or browser game needs light, readable assets.
- You are learning modeling and want finished pieces fast.
- A thumbnail or poster needs bold shapes that read at small size.

## Setup and inputs

- A palette of 5-8 colors chosen before modeling starts.
- Reference images simplified to big shapes, not details.
- Flat shading enabled and auto-smooth off for faceted look.
- A ground plane or diorama base to compose the scene on.
- Grid snapping on for tidy placement of buildings and props.

## Workflow

1. **Block silhouettes first.** Model each object from cubes and cylinders at final proportions; if it reads in grey, color will only help.
2. **Keep face counts honest.** Delete hidden faces, merge coplanar areas, and avoid bevels except tiny ones on hero edges.
3. **Use flat shading.** Shade flat so each face catches light differently; that faceting is the style, not a flaw to hide.
4. **Color by palette.** Assign flat materials from your palette; vary value slightly between neighboring faces instead of adding textures.
5. **Exaggerate proportions.** Chunky trees, oversized roofs, and short cars read better than realistic proportions at low detail.
6. **Compose like a diorama.** Group objects in odd numbers, vary heights, and leave breathing room; rotate the whole base for a pleasing angle.
7. **Light simply.** One sun light plus soft ambient or hemisphere light; strong shadows define facets better than many lamps.
8. **Add small story details.** A path, fence, lamp, or boat tells viewers how the place is used without adding heavy geometry.
9. **Render and shrink-test.** Render, view at thumbnail size, and fix anything that turns into mush before adding more props.

## Worked example

A tiny island: faceted cone mountain, cylinder lighthouse with red stripes, low-poly
pine trees as stacked cones, and a flat blue disc for water. Five colors, no textures,
instantly readable.

## Quality checks

- [ ] Every object reads at thumbnail size without labels.
- [ ] Palette stays limited; no random new color per prop.
- [ ] Flat shading is consistent, with no accidental smooth blobs.
- [ ] Face counts stay low enough for the target device.
- [ ] Silhouettes vary: tall, wide, and small shapes mix well.
- [ ] Lighting shows facets without blowing out bright faces.

## Pitfalls

- Adding detail to fix a weak silhouette instead of reshaping it.
- Using textures and flat colors together, muddying the style.
- Too many colors, so the scene looks like spilled candy.
- Realistic proportions that look unfinished at low detail.
- Smooth shading sneaking in from imported models.
- Filling every corner, leaving no focal point for the eye.

## Practice drill

Build a 30-minute diorama: one building, three trees, a path, and one vehicle, using
only six colors. Render three camera angles and pick the strongest as a poster.

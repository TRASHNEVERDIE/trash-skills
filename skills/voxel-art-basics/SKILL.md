---
name: voxel-art-basics
description: Build chunky voxel models for games and art with clean forms, smart palettes, and tidy exports.
---

# Voxel Art Basics

Voxel art is sculpting with cubes. The grid keeps you honest: forms must be bold, colors
flat, and details suggested rather than carved. It suits cozy dioramas, game props, and
characters that read from far away.

## When to use

- You want blocky characters, houses, or dioramas for a game.
- A 3D look is needed but modeling software feels heavy.
- Assets must match a cube-based world or sandbox game.
- You are making isometric renders for posts or thumbnails.
- A prop set needs fast variations from one base shape.

## Setup and inputs

- A voxel editor such as MagicaVoxel or Goxel (free options exist).
- Grid size decided: 32^3 for props, 64^3 for small scenes.
- Palette of flat colors with light/dark variants per material.
- Reference simplified to boxes: what are the 3 biggest forms?
- Export target known: OBJ/glTF mesh, or render only.

## Workflow

1. **Block the big forms.** Place the largest boxes first: body, roof, trunk. Orbit constantly; voxel models must work from every angle.
2. **Carve and add.** Subtract voxels for windows, mouths, and gaps; add for ears, chimneys, and handles. Small cuts read big.
3. **Color by material.** Assign flat colors per material, then add one darker shade where forms meet to suggest depth.
4. **Use the grid as style.** Keep edges aligned and avoid half-voxel thinking; chunkiness is the charm, so lean into it.
5. **Detail sparingly.** Eyes, buttons, and signs as single voxels or flat decals; if detail needs explaining, simplify it.
6. **Light for render.** Soft sky light plus one directional sun; gentle shadows separate stacked cubes without noise.
7. **Check silhouette angles.** View front, side, and three-quarter; fix shapes that only work from one camera.
8. **Export sensibly.** Export merged mesh for games, keep voxel source file, and note scale so props match each other.

## Worked example

A voxel food cart: box body, striped awning from alternating colored rows, cube wheels,
tiny voxel bottles on the counter, and a sign board. One palette, instant charm, game-
ready.

## Quality checks

- [ ] Model reads from front, side, and three-quarter views.
- [ ] Palette is limited and reused across the set.
- [ ] No floating voxels or accidental holes inside forms.
- [ ] Scale matches sibling props when placed together.
- [ ] Exported mesh keeps colors and correct orientation.
- [ ] Render lighting shows form without harsh black sides.

## Pitfalls

- Over-detailing until the model looks like noise at game distance.
- Rainbow palettes with a new color for every voxel row.
- Building only for one camera angle, ugly from behind.
- Huge grid sizes that make simple props take all day.
- Forgetting to save the voxel source, keeping only the mesh.
- Inconsistent scale across a prop set.

## Practice drill

Model a voxel breakfast set in one sitting: mug, plate, egg, and toast on a 32^3 grid
with eight colors. Render it isometric and use it as a profile banner test.

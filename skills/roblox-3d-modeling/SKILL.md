---
name: roblox-3d-modeling
description: Model props, structures, and assets for Roblox with parts and meshes.
---

# Roblox 3D Modeling

Use this skill when creating props, buildings, vehicles, tools, and
environment assets for your own Roblox game, using Studio parts, unions,
or imported meshes from external modeling tools.

## When To Use

- Building furniture, weapons, machines, trees, or set dressing.
- Deciding between parts, unions, and MeshParts for an asset.
- Optimizing models that hurt performance or collision.
- Creating a consistent asset style for a whole game.

## Choose The Right Method

- Parts: fastest for blocky structures, walls, and simple props.
- Unions: quick boolean shapes inside Studio; watch collision quality.
- MeshParts: best for organic shapes, detailed props, and low part count.
- Packages: reuse and update repeated models across places.

Match the method to how close players get and how often it repeats.

## Workflow

1. Gather reference images and note real-world proportions.
2. Block the silhouette with a few large shapes at game scale.
3. Check scale next to a character before adding detail.
4. Refine shapes, then assign materials and colors from the palette.
5. Set collision, anchoring, and physics properties intentionally.
6. Test in game with movement, camera, and other players nearby.
7. Optimize, name clearly, and store in an organized asset folder.

## Proportions And Scale

- One stud is roughly 0.28 meters, but gameplay feel matters more.
- Doors, chairs, and counters should fit avatar proportions first.
- Exaggerate key features slightly so props read at a distance.
- Keep a scale reference character in your building place.
- Consistent scale across assets makes a world feel believable.

## Parts Building Tips

- Snap increments keep walls aligned and prevent tiny gaps.
- Use cylinders and wedges for roofs, pipes, and ramps.
- Hide interior faces by overlapping shapes cleanly.
- Group finished props as Models with a sensible PrimaryPart.
- Name parts by role, not by default names, in complex builds.

## Mesh Workflow

- Model low-poly first; add detail through shape and texture.
- Keep topology clean, avoid extremely long thin triangles.
- Unwrap UVs with enough space for painted detail where needed.
- Export in a supported format and import as MeshPart.
- Set render fidelity and collision fidelity per asset importance.
- Bake simple color or texture maps instead of many tiny meshes.

## Materials And Color

- Define a palette: main, secondary, accent, trim, and warning colors.
- Use material variety sparingly: wood, metal, plastic, fabric, stone.
- Roughness and metalness change mood more than color alone.
- Repeat materials across assets to unify the world.
- Test colors under the game's actual lighting, not a blank baseplate.

## Collision And Physics

- Decorative meshes usually need simple box or hull collision.
- Precise collision is for stairs, platforms, and gameplay surfaces.
- Disable collision on small clutter players should walk past.
- Anchor static scenery; simulate only what must move.
- Vehicles and tools need mass and center-of-mass attention.
- Test pushing, standing, and jumping on every interactive prop.

## Performance

- Fewer, larger meshes beat hundreds of tiny parts for repeated props.
- Reuse the same MeshPart asset instead of uploading duplicates.
- Keep texture sizes modest; 512 or 1024 pixels covers most props.
- Avoid transparent materials on large surfaces where possible.
- Profile busy scenes and simplify the worst offenders first.

## Style Consistency

- Decide blocky, low-poly smooth, or semi-realistic, and commit.
- Edge treatment matters: sharp, beveled, or chunky across all assets.
- Detail density should match across props of similar importance.
- A style guide with example assets prevents visual drift over updates.

## Quality Checks

- Silhouette recognizable without color or texture.
- Scale correct beside characters, doors, and vehicles.
- No z-fighting, gaps, floating pieces, or inverted normals.
- Collision feels fair: no invisible walls or snagging corners.
- Asset loads quickly and does not spike memory in bulk.
- Model organized, named, and reusable from the asset library.

## Common Pitfalls

- Detailing a prop players only see from fifty studs away.
- Huge textures and triangle counts for background clutter.
- Unions with broken collision used as floors or stairs.
- Forgetting to anchor scenery, causing physics chaos at runtime.
- Copying real-world brands and logos into sellable assets.
- Building every asset at a different scale and style.

## Asset Library Habits

- Folder by category: architecture, nature, props, vehicles, tools.
- Include a thumbnail-friendly preview place for quick browsing.
- Version important assets instead of overwriting silently.
- Delete failed experiments so the library stays trustworthy.

---
name: blender-rigid-body-destruction
description: Stage rigid-body destruction in Blender with fractured pieces, constraints, and controlled collapse timing.
---

# Blender Rigid Body Destruction

Destruction reads well when pieces have varied sizes, constraints break in sequence, and dust/debris
sells scale. Random shattering alone looks like a physics demo.

## When to use

- Collapsing walls, bridges, buildings
- Shattering props and debris for VFX
- Logo destruction stings
- Game cinematics with breaking environments

## Workflow

1. Fracture with Cell Fracture or Voronoi, biasing smaller pieces near impact points.
2. Set piece mass by volume; uniform mass makes big chunks float unrealistically.
3. Use constraints (fixed/breakable) so structures hold, then fail progressively.
4. Animate passive colliders (wrecking ball, vehicle) as the trigger, not keyframed pieces.
5. Substeps up, solver iterations up for stacked pieces; accept slower bake for stability.
6. Add secondary debris: small instanced chunks and a dust volume or particle puff at impact.
7. Bake to keyframes/cache once timing approved; keep an un-baked copy.
8. Vary piece materials slightly (fresh fracture faces lighter) for readability.
9. Camera-shake and sound design sell mass; plan them with the sim.
10. Check first-contact frames for interpenetration pops.

## Quality checks

- Collapse timing matches story beats
- Pieces settle without jitter or explosions
- Size variation reads natural, not uniform cubes
- Dust/debris supports scale
- Bake reproducible and editable via copy
- No pieces tunneling through ground

## Pitfalls

- All pieces same size and mass
- Constraints too strong: nothing breaks; too weak: pre-collapse
- Solver substeps too low for stacks
- Fracture faces same material as exterior
- Simming before camera is locked
- No secondary debris: destruction feels weightless

---
name: blender-cloth-simulation-garments
description: Simulate cloth garments and flags in Blender with pinning, sewing, and collision settings that hold up in animation.
---

# Blender Cloth Simulation Garments

Cloth quality is pattern plus parameters: a garment cut like real clothing drapes like clothing; a
tube around a body drapes like a tube.

## When to use

- Character clothing in animation
- Flags, banners, curtains, capes
- Product drapes and tablecloths
- Stylized cloth for motion graphics

## Workflow

1. Model the garment slightly larger than the body with even quad topology; density drives fold detail.
2. Pin waistbands, shoulders, or flag edges via vertex groups with animated pin targets if needed.
3. Set cloth quality steps and collision quality high enough to avoid tunneling at animation speed.
4. Tune mass, tension, compression, and bending stiffness by fabric: silk low bending, denim high.
5. Enable self-collision for layered garments; accept the cost only where folds touch.
6. Add collision objects for body with margin; too small margin causes jitter, too large floats cloth.
7. Pre-roll the sim 20-30 frames before action so cloth settles from rest pose.
8. Use sewing springs / shrink factor when building from flat patterns.
9. Bake the cache once approved; keep a low-res proxy sim for layout.
10. Check worst frames: fast turns, sitting, arm raises for clipping.

## Quality checks

- No body clipping in extreme poses
- Folds scale matches fabric type
- Pinned areas stay put without stretching
- Cloth settles before action starts
- Cache stable across replays
- Seams and hems remain readable

## Pitfalls

- Garment modeled skin-tight with no ease
- Collision margin zero: constant jitter
- Sim starting at frame 1 of action, cloth exploding
- Self-collision off on layered outfits
- Topology too sparse for the fold detail wanted
- Baking before animation is final

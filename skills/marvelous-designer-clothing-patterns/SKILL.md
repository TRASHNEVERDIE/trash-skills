---
name: marvelous-designer-clothing-patterns
description: Create garments in Marvelous Designer from sewing patterns, simulate drape, and export for characters.
---

# Marvelous Designer Clothing Patterns

Real patterns drape like real clothes: grain direction, seam allowances, and fabric physics in
Marvelous Designer beat sculpted cloth for believability.

## When to use

- Character outfits for film/games
- Fashion visualization
- Cloth base for sculpting detail
- Costume design exploration

## Workflow

1. Import avatar in A/T pose at correct scale; set arrangement points for pattern pieces.
2. Draft patterns from measurements: bodice, sleeves, skirt with seam lines matching garment design.
3. Sew seams segment by segment; check sewing direction before simulating.
4. Simulate with fabric presets (cotton, denim, silk) tuning stiffness/stretch by material.
5. Pin/arrange stubborn pieces; use steam/pressure tools to settle cloth.
6. Grade fit: ease at bust/waist/hip, check strain map for tight spots.
7. Add details: buttons, zippers, topstitching, thickness and solidify for render.
8. Pose avatar or import animation cache; simulate garment over motion with cache.
9. Retopologize/UV export mesh for engine; bake normal detail from high-res sim.
10. Export with correct scale/orientation for target DCC.

## Quality checks

- Garment fits with believable ease
- Strain map shows no impossible tightness
- Seams align and drape naturally
- Fabric behavior matches material choice
- Animation cache sim stable
- Export scale/UVs pipeline-ready

## Pitfalls

- Patterns ignoring grain direction
- Sewing reversed: garment inside-out
- Simulating before arranging pieces
- One fabric preset for every garment
- Skin-tight fit with zero ease
- Exporting dense sim mesh raw to game

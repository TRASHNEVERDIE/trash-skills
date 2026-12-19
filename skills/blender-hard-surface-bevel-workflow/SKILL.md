---
name: blender-hard-surface-bevel-workflow
description: Model crisp hard-surface props with bevel weights, weighted normals, and non-destructive modifier stacks.
---

# Blender Hard Surface Bevel Workflow

Hard-surface quality lives in edge highlights: a perfectly sharp CG edge catches no light and reads
fake. Controlled bevels plus weighted normals give machined realism.

## When to use

- Weapons, vehicles, robots, appliances, sci-fi props
- Models needing clean reflections on flat panels
- Game assets baking normals from a high-poly version
- Product visualization of manufactured objects

## Workflow

1. Block out primary forms with booleans and primitives; keep segment counts low until silhouette is approved.
2. Apply scale (Ctrl+A) before beveling so bevel width is uniform in world units.
3. Mark sharp edges with bevel weight or angle limits rather than beveling every edge equally.
4. Add a Bevel modifier (Weight limit, 2-3 segments, profile 0.7) above a Weighted Normal modifier.
5. Use smooth-by-angle shading so flat panels stay flat while bevels shade as a gradient.
6. Cut panel lines as inset geometry or boolean grooves; avoid texture-only lines on hero props.
7. Bevel boolean cutter edges too, or intersections show razor-sharp CG edges.
8. Inspect under a striped HDRI or matcap to reveal pinching before detailing.
9. Keep modifiers live until UV/bake stage; duplicate the object for the applied bake version.
10. Name objects by part so the stack stays navigable in a complex prop.

## Quality checks

- Edge highlights continuous, no seams across flat panels
- Bevel width consistent relative to part size
- No n-gon shading artifacts at boolean intersections
- Silhouette reads at thumbnail size
- Stack order: mirror, bevel, then weighted normals
- Reflections flow without ripples on panels

## Pitfalls

- Beveling before applying scale gives uneven widths
- Excess bevel segments on tiny edges cause overlap
- Weighted normals without auto-smooth smear panel shading
- Boolean cutters left visible in render collections
- Detailing before silhouette approval locks a weak design
- One bevel width for all parts ignores scale hierarchy

---
name: houdini-procedural-modeling-networks
description: Build procedural models in Houdini SOP networks driven by parameters, attributes, and copy-to-points logic.
---

# Houdini Procedural Modeling Networks

Procedural modeling pays off when designs change: parameters regenerate stairs, buildings, or props
at any size without remodeling.

## When to use

- Architecture: stairs, facades, city blocks
- Game level dressing and modular kits
- Product variants from one network
- Scatter and environment systems

## Workflow

1. Define parameters first: width, height, count, seed; expose on a control null/HDA.
2. Build with primitives and transforms driven by channel references to parameters.
3. Use attributes (pscale, orient, Cd) to vary copies via Copy to Points.
4. Scatter points with masks from noise, slope, or painted attributes.
5. Boolean and polybevel for hard-surface detail inside the network.
6. Keep network readable: color-code nodes, add network boxes and comments.
7. Randomize with seed attribute so variants are reproducible.
8. Pack/optimize output: merge, fuse points, compute normals, set pivot.
9. Wrap as HDA with sensible parameter ranges and presets.
10. Test extremes: min/max parameters must not break topology.

## Quality checks

- Parameters regenerate clean variants
- Extremes do not break the network
- Attributes drive variation reproducibly
- Output clean: normals, pivots, groups
- Network readable by another artist
- Performance acceptable at max count

## Pitfalls

- Hardcoded numbers scattered through nodes
- Random without seed: changes every cook
- Network spaghetti with no organization
- No parameter limits: users break it
- Output with flipped normals/unmerged points
- Procedural for a one-off that modeling does faster

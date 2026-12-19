---
name: blender-particle-hair-grooming
description: Groom particle hair and fur in Blender with guides, clumping, and children settings for characters and animals.
---

# Blender Particle Hair Grooming

Hair grooming is sculpture with thousands of curves: guides define flow, children add density, and
clumping/noise keep it from looking like a wig of wires.

## When to use

- Character hair, beards, eyebrows
- Animal fur and creature coats
- Stylized hair for animation
- Grass/fur-like set dressing

## Workflow

1. Block hair mass with a scalp cap mesh and density painted by vertex groups (hairline, parting).
2. Comb guide hairs following growth direction; use cut/puff tools for silhouette.
3. Set children to Interpolated for even coverage; simple children for clumped fur.
4. Add clumping with noise so strands group into locks, not uniform fuzz.
5. Use kink (curl/wave) settings matched to hair type; small amplitude, high frequency for frizz control.
6. Shade with Principled Hair BSDF; randomize color per strand via particle info.
7. Check groom from all camera angles; back and sides are where wigs reveal themselves.
8. For animation, enable hair dynamics with stiffness so it lags but does not whip.
9. Render test at final resolution: strand thickness is resolution-dependent.
10. Convert to curves only if the pipeline demands it; keep particle original.

## Quality checks

- Hairline and parting believable
- Silhouette matches design from all angles
- Clumping reads as locks, not noise
- No scalp show-through at parting
- Dynamics stable, no scalp penetration
- Render time acceptable at final res

## Pitfalls

- Uniform density including forehead and ears
- Guides combed against growth direction
- Children count masking bad guides
- Strand thickness tuned at preview resolution only
- Dynamics so loose hair flies during dialogue
- Perfect symmetry in the groom

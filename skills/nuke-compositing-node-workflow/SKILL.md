---
name: nuke-compositing-node-workflow
description: Composite VFX shots in Nuke with node organization, premultiplication discipline, and color pipeline awareness.
---

# Nuke Compositing Node Workflow

Nuke compositing is data management: linear workflow, correct premult, and organized nodes let shots
survive revisions and other artists.

## When to use

- Film/TV VFX shot compositing
- CG integration over live plates
- Cleanup, set extension, sky replacement
- Multi-pass CG beauty assembly

## Workflow

1. Set project color management (OCIO/ACES) and read plates in correct space; work linear.
2. Organize nodes left-to-right/backdrop sections: plate prep, CG, integration, grade, grain.
3. Respect premultiplication: unpremult before color ops on alpha edges, repremult after.
4. Rebuild beauty from passes and compare to CG beauty to catch missing passes.
5. Key/rotoscope with edge refinement; check mattes in alpha view, not just RGB.
6. Match CG black/white, light direction, and atmospheric perspective to plate.
7. Add defocus, motion blur, chromatic aberration matching plate lens.
8. Grain last, matched to plate grain size/intensity per channel.
9. Render with slate/metadata; version scripts shot_v001 etc.
10. QC at 100 percent and in motion; stills hide edge chatter.

## Quality checks

- Beauty rebuild matches CG render
- Edges clean in alpha and RGB
- Color pipeline consistent, no double transforms
- Grain/defocus match plate
- Script organized and versioned
- Shot holds in motion, not just stills

## Pitfalls

- Color correcting premultiplied edges: dark fringes
- Working in sRGB in a linear pipeline
- Node spaghetti nobody can revise
- Grain added before grade
- Checking only a hero still frame
- Missing passes discovered at final render

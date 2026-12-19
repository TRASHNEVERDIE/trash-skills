---
name: blender-shape-keys-facial-expressions
description: Sculpt facial expression shape keys and drive them with bones or sliders for believable performance.
---

# Blender Shape Keys Facial Expressions

Shape keys capture what bones cannot: lip curls, cheek raises, nose wrinkles. Corrective keys fix
what combinations break.

## When to use

- Dialogue close-ups and facial animation
- Game characters using blendshape facial rigs
- Stylized characters where bones distort the mesh
- Viseme-based lip-sync pipelines

## Workflow

1. Start from neutral Basis: mouth closed, eyes open, loops ringing lips and eyelids.
2. Sculpt one expression per key: smile, frown, brow raise/lower, blink, jaw open, pucker, sneer.
3. Edit in Sculpt mode with symmetry, then hand-refine asymmetry.
4. Keep movement local; a smile must not drag ears or neck.
5. Build corrective keys for combinations, driven by the product of both values.
6. Drive keys from control bones or expose sliders in a custom panel.
7. Add viseme keys (AA, EE, OO, M/B/P, F/V) subtler than expressions if lip-sync is planned.
8. Test blink fully closes without eyelid clipping the eyeball.
9. Check 0.5 values: mid-poses should read as transitions, not melts.
10. Export-test to the target engine; some cap blendshape counts.

## Quality checks

- Blink closes, lips seal on M/B/P
- Each key readable at thumbnail size
- Combinations corrected, no interpenetration
- Mid-values interpolate cleanly
- Ranges clamped unless overdrive intended
- Left/right variants available for asymmetry

## Pitfalls

- Sculpting on a non-neutral basis skews every key
- Vertices moved until topology folds inside-out
- Overlapping keys fight each other
- Correctives forgotten until animation review
- Eyeball/eyelid size mismatch
- Expressions so extreme that 1.0 is unusable

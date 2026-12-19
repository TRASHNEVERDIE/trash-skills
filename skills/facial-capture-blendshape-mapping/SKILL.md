---
name: facial-capture-blendshape-mapping
description: Map facial capture (ARKit/iPhone or markerless) to character blendshapes with calibration and smoothing.
---

# Facial Capture Blendshape Mapping

Facial capture mapping is translation: actor expressions to character shapes, calibrated so neutral
is neutral and extremes do not break the mesh.

## When to use

- VTuber/avatar live performance
- Game cutscene facial animation
- Virtual production previs
- Social AR filters

## Workflow

1. Capture neutral calibration pose per actor/session; store offsets.
2. Map capture coefficients to character blendshapes (ARKit 52 as common basis).
3. Scale per-shape gains: character stylization may need 0.7x jaw, 1.3x brow, etc.
4. Smooth temporally with low-pass tuned to avoid lag on plosives/blinks.
5. Add corrective shapes for combinations capture cannot express.
6. Drive head/eye gaze separately; pupils sell life more than mouth precision.
7. Handle tracking loss: ease to neutral instead of freezing mid-expression.
8. Record raw coefficients alongside baked animation for re-mapping.
9. Test speech, smile, frown, blink extremes on final character.
10. Latency budget for live use: capture, solve, render under ~100ms.

## Quality checks

- Neutral truly neutral, no resting grimace
- Extremes expressive without mesh breaking
- Blinks and plosives crisp, not laggy
- Gaze alive and directed
- Tracking loss recovers gracefully
- Raw data archived for re-map

## Pitfalls

- No calibration: actor neutral becomes character frown
- One-to-one gains on stylized character
- Over-smoothing speech into mumbling
- Eyes frozen while face performs
- Freezing on tracking loss live
- Baking only, discarding raw coefficients

---
name: blender-compositor-color-management
description: Grade renders in the Blender compositor with AgX, denoising, and layered passes.
---

# Blender Compositor Color Management

Color management decides whether a render looks filmic or washed out. AgX handles saturated
highlights gracefully; passes fix one element without re-rendering.

## When to use

- Final stills and animation needing a grade
- Combining layers, glow, and depth of field
- Matching CG to live-action plates
- Product shots needing precise brand color

## Workflow

1. Set view transform to AgX for photoreal work; Standard only for data passes.
2. Enable passes: Combined, Diffuse, Glossy, Emission, Z, Cryptomatte.
3. Denoise in compositor with normal/albedo guides, not viewport-only.
4. Grade in order: exposure/white balance, contrast, saturation, creative balance.
5. Add Glare glow masked to emitters so the frame does not bloom.
6. Use Cryptomatte to adjust one object without re-rendering.
7. Prefer real camera DOF over Z-pass DOF for hero shots.
8. Check grade in grayscale for value structure.
9. Export 16-bit EXR/PNG masters; sRGB copies for clients.
10. Save the setup as a node-group preset for the project.

## Quality checks

- Highlights roll off without hue clipping
- Blacks not crushed, shadow detail survives
- Glow localized to emitters
- Passes recombine to match beauty
- Deliverable color space matches viewing context
- Skin tones stay believable after saturation

## Pitfalls

- Grading in Standard then switching to AgX at delivery
- Double denoising smears detail
- Saturation until skin goes orange
- JPEG master blocks client revisions
- Alpha mishandling fringes composites
- Grading on an uncalibrated bright display only

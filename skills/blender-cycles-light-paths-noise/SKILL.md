---
name: blender-cycles-light-paths-noise
description: Cut Cycles render noise and time by tuning light paths, clamping, and adaptive sampling per scene type.
---

# Blender Cycles Light Paths Noise

Noise in Cycles is a sampling budget problem: spend samples where light is hard to find, clamp
fireflies, and stop paths that contribute nothing visible.

## When to use

- Interior scenes with small bright windows
- Product renders with caustic-heavy glass/metal
- Animation where per-frame time must be predictable
- GPU renders hitting memory limits

## Workflow

1. Identify noise source first: render passes to see if diffuse, glossy, or volumetrics dominate.
2. Set adaptive sampling threshold (0.01 hero, 0.05 preview) with a sane max-sample cap.
3. Reduce max bounces: diffuse 4, glossy 4, transmission 6; interiors rarely benefit beyond that.
4. Clamp indirect light (e.g. 10) to kill fireflies from tiny bright sources; avoid clamping direct.
5. Use light portals for window-lit interiors so samples find the opening efficiently.
6. Enlarge tiny emissive meshes or replace with area lights; small bright sources are noise factories.
7. Enable caustics only when visible in frame; otherwise disable reflective/refractive caustics.
8. Use the compositor denoiser with albedo/normal guides and enough samples that it does not smear.
9. Render a single noisy crop region to A/B settings before committing full frames.
10. For animation, lock noise seed/pattern choices to avoid boiling between frames.

## Quality checks

- Noise even across frame, no firefly clusters
- Render time per frame predictable
- Denoised result retains texture detail
- Glass/metal still read correctly after clamps
- Preview and final settings documented in file
- No temporal boiling in animation tests

## Pitfalls

- Raising samples globally instead of fixing the light setup
- Clamping direct light dulls highlights
- Denoiser hiding insufficient samples as watercolor smear
- Caustics on by default costing hours invisibly
- Tiny emissive planes as main interior lights
- Changing settings between frames of a sequence

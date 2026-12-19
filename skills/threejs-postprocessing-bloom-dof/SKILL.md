---
name: threejs-postprocessing-bloom-dof
description: Add bloom, depth of field, and color grading passes in Three.js with EffectComposer without tanking frame rate.
---

# Threejs Postprocessing Bloom Dof

Post-processing sells polish but costs fill rate. Order passes correctly, render at sensible
resolution, and keep an off switch for weak devices.

## When to use

- Product hero shots with glowing accents
- Cinematic web scenes and portfolios
- Games needing vignette/grade cohesion
- Highlighting interactive elements with glow

## Workflow

1. Set up EffectComposer with RenderPass first, then effects, OutputPass last for color space.
2. UnrealBloomPass: threshold high (0.85+) so only bright emitters bloom; strength modest, radius tuned.
3. Use selective bloom via layers or luminance threshold; full-scene bloom washes UI-like elements.
4. BokehPass DOF: focus distance from camera target, aperture subtle; check edge bleeding artifacts.
5. Add FXAA/SMAA pass when composer disables default MSAA, or use WebGL2 multisampled render target.
6. Half-resolution bloom internally; full-res blur passes are the usual FPS killer.
7. Grade with a LUT or color-correction shader pass after bloom, before output.
8. Detect device tier and disable DOF/bloom on low-end or when FPS drops.
9. Resize composer and passes with the canvas, including pixel ratio changes.
10. Compare with/without at same exposure; bloom often needs scene exposure lowered.

## Quality checks

- Glow localized, text/UI unaffected
- DOF focus tracks subject, edges clean
- Frame rate holds on mid-tier mobile
- No double tone-mapping (washed or crushed)
- Resize keeps effects aligned
- Fallback path tested with effects off

## Pitfalls

- Bloom threshold zero: whole scene hazes
- Composer without AA: jagged edges return
- DOF aperture so strong it looks like a tilt-shift toy
- Pass order wrong: grade applied before bloom
- Pixel ratio 3 plus full-res passes melts phones
- No resize handling: stretched effect buffers

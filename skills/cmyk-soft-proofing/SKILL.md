---
name: cmyk-soft-proofing
description: Soft-proof CMYK print work on screen so colors, blacks, and skin tones survive the press.
---

# Cmyk Soft Proofing

Soft-proof CMYK print work on screen so colors, blacks, and skin tones survive the press.

## When to use

- Designs approved in RGB keep printing dull, muddy, or shifted.
- Photography, brand colors, and rich blacks need press-realistic previews.
- Clients must approve color without a physical proof every time.

## Inputs to gather

- Printer ICC profile, paper type, and total ink limit for the job.
- Calibrated monitor status and viewing light conditions.
- Critical colors: brand, skin tones, product colors that must match.

## Workflow

1. **Calibrate the display:** A profiled monitor at print-like brightness is the foundation; uncalibrated screens lie confidently.
2. **Proof with the right profile:** Simulate the actual press and paper, including paper white and black ink behavior.
3. **Hunt out-of-gamut colors:** Neon, saturated blues and greens, and bright oranges that CMYK cannot reach; adjust deliberately.
4. **Check blacks and neutrals:** Rich black recipes for solids, neutral grays that will not shift magenta or green on press.
5. **Inspect total ink:** Shadow areas under the press limit to avoid setoff and muddy detail.
6. **Compare proof views:** Toggle simulation to educate clients why the print will differ from their phone screen.
7. **Order a hard proof for critical jobs:** Soft proofing narrows risk; a contract proof settles disputes.

## Quality checks

Verify these on a physical proof or realistic mockup, not only on screen:

- [ ] Correct printer and paper profile applied.
- [ ] Out-of-gamut colors identified and adjusted.
- [ ] Blacks and neutrals verified in channel values.
- [ ] Total ink within press limits.
- [ ] Client approved the simulated view, not RGB.

## Pitfalls

Watch for these common failure modes before approving production:

- Approving saturated RGB colors that CMYK cannot print.
- Monitor at full brightness making print look dark.
- Gray backgrounds shifting color on press.
- Skipping hard proof on a color-critical reprint.

## Handoff

Deliver proofed print file with profile noted and a client approval record of the simulation.

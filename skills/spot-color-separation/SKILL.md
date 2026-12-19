---
name: spot-color-separation
description: Prepare spot-color separations for screen print, packaging, and labels where exact ink colors matter.
---

# Spot Color Separation

Prepare spot-color separations for screen print, packaging, and labels where exact ink colors matter.

## When to use

- A design prints in one to four spot inks instead of CMYK.
- Brand colors must match exactly across packaging or merch runs.
- Overlaps, traps, and knockouts need planning before plating.

## Inputs to gather

- Ink list with Pantone or manufacturer codes, substrate, and print method.
- Artwork with elements assigned to intended inks, including white underbase needs.
- Registration tolerance and trapping requirements from the printer.

## Workflow

1. **Assign every element an ink:** No element left in RGB or CMYK; name spot channels exactly as the printer expects.
2. **Plan overlaps deliberately:** Decide where inks overprint, knock out, or trap, especially light ink beside dark.
3. **White underbase logic:** On dark substrates, underbase shape slightly choked so white does not peek at edges.
4. **Halftones in spot work:** Tints of a spot ink need screen angles and minimum dot sizes the process can hold.
5. **Preview separations:** View each channel alone and combined; check for stray pixels and unintended elements.
6. **Proof with ink drawdowns:** Physical ink on the actual substrate beats screen simulation for approval.
7. **Export with channels intact:** PDF preserving spot colors, overprint settings verified in output preview.

## Quality checks

Verify these on a physical proof or realistic mockup, not only on screen:

- [ ] Every element assigned to a named spot ink.
- [ ] Overlaps, knockouts, and traps intentional.
- [ ] Underbase choked correctly for dark substrates.
- [ ] Each channel clean when viewed alone.
- [ ] Physical ink proof approved on substrate.

## Pitfalls

Watch for these common failure modes before approving production:

- Brand color left as CMYK build that drifts per run.
- White halo around art on dark garments or board.
- Tiny halftone dots the screen cannot hold.
- Spot channels renamed so the printer remaps wrongly.

## Handoff

Deliver separated print file, ink list with codes, and channel preview sheets.

---
name: print-design-specs
description: Prepare files with correct DPI, CMYK, bleed, and formats so print shops produce clean results.
---

# Print Design Specs

Print failures are usually file failures: low resolution, RGB colors shifting, text trimmed off. Ten minutes of specs saves a reprint.

## When to use

- Sending posters, flyers, labels, or banners to a print shop
- Printed colors look dull or different from screen
- Text or borders got cut at the edge

## Key principles

- 300 DPI at final size for print; 150 DPI minimum for large banners
- CMYK for print, RGB for screen; expect some color shift
- Bleed 3-5mm beyond trim, safe margin 5mm inside
- Embed or outline fonts; package linked images
- PDF is the print shop's favorite format

## Workflow

1. Ask the print shop for size, bleed, and format requirements.
2. Set document at final size plus bleed on all sides.
3. Design in CMYK, check rich black for large dark areas.
4. Keep text and logos inside the safe margin.
5. Place images at 300 DPI effective resolution.
6. Outline fonts or embed them in the PDF.
7. Export PDF/X or high-quality PDF with bleed marks if asked.
8. Proof one copy before bulk printing.

## Quality checks

- [ ] Effective image resolution at least 300 DPI at print size
- [ ] Bleed extends background art past every trim edge
- [ ] No important content within 5mm of the edge
- [ ] Colors converted to CMYK and proofed
- [ ] Fonts embedded; file opens correctly on another computer

## Pitfalls

- Sending a 72 DPI screenshot for an A3 poster.
- RGB neon colors turning muddy in CMYK.
- White edges because bleed was missing.
- Missing fonts replaced by the print shop's defaults.
- Skipping the proof copy on a bulk order.

## Example

An A5 flyer: 148x210mm plus 3mm bleed, CMYK PDF, 300 DPI photos, WhatsApp number well inside safe margin.

## Quick tips

- Start simple, test at real size, then polish details.
- Keep source files organized so the next design is faster.
- Ask one honest viewer what they notice first; fix that first.

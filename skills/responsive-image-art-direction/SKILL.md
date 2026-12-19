---
name: responsive-image-art-direction
description: "Crop and serve images per breakpoint so subjects stay framed and pages stay fast on every screen."
---

# Responsive Image Art Direction

Crop and serve images per breakpoint so subjects stay framed and pages stay fast on every screen.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- Hero images crop faces out on mobile.
- Pages ship desktop images to phones.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Define focal points for every important image at upload time.
2. Set crop ratios per breakpoint instead of one crop scaled down.
3. Use srcset and sizes so browsers pick the right file.
4. Art-direct hero and product shots separately for portrait screens.
5. Compress with modern formats and lazy-load below the fold.
6. Reserve aspect-ratio boxes to prevent layout shift.
7. Test on a slow connection and a small low-end phone.

## Quality checks

- [ ] Faces and products stay in frame on mobile.
- [ ] Image weight matches the display size.
- [ ] No layout shift while images load.
- [ ] Alt text describes the cropped content.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- One crop for every screen size.
- Hiding the subject behind text overlays.
- Uploading 4000-pixel images for thumbnails.
- Lazy-loading the hero image.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.

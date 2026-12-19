---
name: accessibility-design
description: Design for contrast, tap targets, and readable text so everyone can use your product.
---

# Accessibility in Design

Accessibility is not charity; it is usability for people in sunlight, with old phones, big fingers, or low vision — which is most users sometimes.

## When to use

- Designing apps, posters, or content for a wide audience
- Users complain text is small or buttons hard to tap
- Checking a design before launch or print

## Key principles

- Contrast: 4.5:1 body text, 3:1 large text and icons
- Tap targets at least 44x44 px with spacing between
- Never use color alone to convey meaning
- Readable fonts: avoid thin weights and tiny sizes
- Support zoom and larger system font settings

## Workflow

1. Run text/background pairs through a contrast checker.
2. Measure tap targets on real phone screens.
3. Add labels or icons beside color-coded status.
4. Set minimum body size 16px, captions 12px absolute floor.
5. Test with phone brightness low and in bright light.
6. Try navigating with one hand and larger font settings.
7. Add alt text to important images in posts and apps.

## Quality checks

- [ ] All text passes AA contrast on its background
- [ ] Buttons easy to tap without hitting neighbors
- [ ] Status understandable in grayscale
- [ ] Layout survives 200% text zoom without breaking
- [ ] Key images have descriptive alt text

## Pitfalls

- Light grey text on white for elegance.
- Tiny icon-only buttons with no labels.
- Red/green only indicators for success and error.
- Text baked into images that screen readers cannot read.
- Hover-only interactions that fail on touch screens.

## Example

A promo post: dark text on light background, big price, button-like call to action, alt text describing the offer.

## Quick tips

- Start simple, test at real size, then polish details.
- Keep source files organized so the next design is faster.
- Ask one honest viewer what they notice first; fix that first.

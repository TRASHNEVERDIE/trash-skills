---
name: parallax-scroll-web-design
description: Design parallax scrolling pages with depth layers that respect performance and motion settings.
---

# Parallax Scroll Web Design

Design parallax scrolling pages with depth layers that respect performance and motion settings.

## When to use
- A landing page wants depth and storytelling through scroll.
- Parallax must not hurt readability or speed.
- Mobile and reduced-motion users need alternatives.

## Inputs to gather first
- Story sections and imagery layers.
- Performance budget and device targets.
- Brand motion guidelines.

## Workflow
1. Use parallax for atmosphere, never for essential text.
2. Limit layers and movement distance for subtlety.
3. Preload and compress layered imagery.
4. Provide reduced-motion and mobile fallbacks.
5. Keep scroll behavior native, no hijacking.
6. Test frame rate on mid-range phones.

## Quality checks
- [ ] Text remains readable over moving layers.
- [ ] Page scrolls smoothly on mid-range devices.
- [ ] Reduced-motion setting disables the effect.
- [ ] Content is complete with animation off.

## Pitfalls
- Scroll-jacking that fights the user.
- Huge layered images delaying first paint.
- Motion sickness from excessive movement.

## Deliverable
Layer spec, fallback design, and performance checklist.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.

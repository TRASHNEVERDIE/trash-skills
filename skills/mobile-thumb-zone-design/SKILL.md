---
name: mobile-thumb-zone-design
description: Design mobile layouts around thumb reach, one-handed use, and safe zones for primary actions.
---

# Mobile Thumb Zone Design

Design mobile layouts around thumb reach, one-handed use, and safe zones for primary actions.

## When to use

- Primary actions sit in hard-to-reach top corners
- One-handed use is common (commute, carrying, accessibility)
- Large phones make top navigation costly

## Workflow

1. **Map reach zones** — natural, stretch, and hard zones for the target device sizes; primary actions in natural zone.
2. **Move primaries down** — bottom navigation, bottom sheets, and floating actions within thumb arc; destructive actions out of accidental range.
3. **Size touch targets** — minimum 44-48dp targets with spacing; test with real thumbs, not mouse clicks.
4. **Design for grip shifts** — frequent flows completable one-handed; two-handed gestures only for optional shortcuts.
5. **Respect safe areas** — home indicator, gesture bars, and notches; bottom actions padded above system gestures.
6. **Test left-handed use** — mirror considerations for edge gestures and one-handed reach on both sides.
7. **Validate on devices** — real phones in motion (walking, one hand occupied) reveal what desk testing misses.

## Quality checks

- [ ] Primary actions sit in natural thumb zone
- [ ] Targets meet size/spacing minimums
- [ ] Core flows work one-handed
- [ ] Safe areas and gesture conflicts handled
- [ ] Tested on real devices, both hands

## Pitfalls

- **Save button top-right, Cancel bottom-left chaos:**
- **Tiny icon targets packed together:**
- **Bottom actions colliding with gesture bar:**
- **Designing on desktop-sized canvas for mobile:**

## Deliverable

A thumb-zone layout audit with action placement and target-size fixes.


## Notes

- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.
- Prefer the smallest test that could change your mind over a comprehensive study.
- Pilot on a small scale before rolling the method out to the whole team.

---
name: responsive-type-scale-design
description: Design responsive type scales that keep hierarchy from phone to desktop.
---

# Responsive Type Scale Design

Design responsive type scales that keep hierarchy from phone to desktop.

## When to use
- Headlines overwhelm mobile or body text shrinks on desktop.
- Type sizes were chosen per screen with no system.
- Long words and translations break layouts.

## Inputs to gather first
- Content types: display, headings, body, captions.
- Breakpoints and container widths.
- Language and average word length.

## Workflow
1. Define a modular scale with a sensible ratio.
2. Set fluid sizes with clamp between min and max.
3. Protect body text minimums for readability.
4. Test hierarchy with real headlines, not lorem ipsum.
5. Check line length and line height at each breakpoint.
6. Document tokens so developers implement the same scale.

## Quality checks
- [ ] Hierarchy is obvious at every viewport width.
- [ ] Body text never drops below readable size.
- [ ] Long headlines wrap without overflow.
- [ ] Scale tokens match the implemented CSS.

## Pitfalls
- Scaling all text by viewport width alone.
- Display sizes that push content off mobile screens.
- Different scales invented per page.

## Deliverable
Type scale tokens, breakpoint table, and specimen page.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.

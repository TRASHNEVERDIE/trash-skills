---
name: anti-slop-ui
description: Design interfaces that avoid generic AI-generated aesthetics by grounding choices in the product, content, and real constraints.
---

# Anti-Slop UI

## When to use

Use this skill whenever designing or reviewing a web or app
interface and the risk is a generic, template-looking result: the
same purple gradient, the same three feature cards, the same hero
with a vague headline and two buttons. It applies to landing
pages, dashboards, tools, and marketing sites alike.

## What "slop" looks like

- Gradient mesh backgrounds and glowing blobs with no relation to
  the brand or content.
- Identical rounded cards, each with an icon in a tinted circle,
  a two-word heading, and one filler sentence.
- Stock phrases in the layout itself: "Features", "How it works",
  "Testimonials", in that order, regardless of the product.
- Everything centered, everything the same size, no hierarchy.
- Decorative elements that carry no information: floating shapes,
  random badges, fake statistics.
- A design that could have any logo swapped in and still "work".

## Core principle

Every visual decision should be traceable to something specific:
the product's actual content, its users, its data, or a deliberate
brand choice. If a choice could be pasted into any other product
unchanged, it is probably slop.

## Workflow

### 1. Start from content, not layout

- Write the real content first: actual headings, actual numbers,
  actual names, actual screenshots or data.
- List what the user must accomplish on this screen, in order.
- Identify the one thing this product does that others do not;
  the design should make that thing visible, not bury it.

### 2. Choose a point of view

- Pick a deliberate aesthetic direction and commit: editorial,
  industrial, playful, austere, dense-and-expert, warm-and-craft.
- Derive type, color, spacing, and shape from that direction.
  A dense expert tool and a children's app should not share a
  component style.
- Limit the palette: one primary color used with intent beats a
  rainbow of accent tints. Neutrals should have a temperature
  (warm gray or cool gray), not default pure gray.

### 3. Build hierarchy with real contrast

- Make the most important element obviously biggest or boldest.
  If everything shouts, nothing does.
- Use size, weight, spacing, and position before reaching for
  color or boxes to separate sections.
- Let some areas be quiet. White space around one strong element
  looks confident; borders around everything looks anxious.
- Align to a grid, then break it once, on purpose, where emphasis
  is needed.

### 4. Use specifics instead of decoration

- Replace generic icons with the product's real artifacts: a
  chart with real labels, a photo of the actual thing, a code
  snippet that actually runs, a map of the actual area.
- Numbers should be true and checkable, or omitted.
- Buttons should say what happens: "Download the report" beats
  "Get started" when the action is a download.

### 5. Sweat the details templates skip

- Empty states, loading states, and error states designed, not
  defaulted.
- Focus states visible, tap targets generous, text contrast
  meeting accessibility ratios.
- Typography with real hierarchy: a display face used sparingly,
  body text at a readable size and line height.
- Microcopy in the product's voice, including the boring parts.

## Quality checks

- Logo-swap test: mentally replace the brand with a competitor.
  If nothing looks wrong, the design is too generic.
- Squint test: blur your vision; the hierarchy should still show
  what matters first, second, third.
- Content test: remove all decoration. Is the page still clear
  and useful? Decoration should add, not substitute.
- Specificity test: point at five elements and explain why each
  looks the way it does, citing content or users. "It looked
  modern" is not a reason.
- Screenshot test: would this screen be recognizable in a feed of
  similar products, or does it blend in?

## Common pitfalls

- Adding gradients, glassmorphism, or shadows to fix a layout that
  is actually suffering from weak hierarchy.
- Copying a trendy reference pixel-for-pixel, including its
  content structure, for an unrelated product.
- Using lorem-style filler during design, then discovering real
  content does not fit the pretty boxes.
- Treating dark mode as inverting colors rather than rebalancing.
- Over-rounding every corner and over-padding every card until the
  interface feels like inflated plastic.
- Designing only the happy-path desktop view and letting mobile,
  errors, and empty states fall apart.

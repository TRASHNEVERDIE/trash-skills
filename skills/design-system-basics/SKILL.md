---
name: design-system-basics
description: Build tokens and components so every screen of a product stays consistent as it grows.
---

# Design System Basics

A design system is a shared kit of colors, spacing, and components. It stops every new screen from becoming a new invention.

## When to use

- An app or website has grown past a few screens
- Buttons and cards look slightly different everywhere
- Multiple people design or build the same product

## Key principles

- Tokens first: named colors, spacing, radii, font sizes
- Components are built once, used everywhere
- States matter: default, hover, pressed, disabled, error
- Document usage with examples, not just pictures
- Start small: buttons, inputs, cards cover most screens

## Workflow

1. Audit existing screens and list repeated elements.
2. Define tokens: color, spacing scale, radius, type scale.
3. Build core components with all their states.
4. Write one-line usage rules per component.
5. Create page templates from components: list, detail, form.
6. Version the kit file and note changes.
7. Review new screens against the system before shipping.

## Quality checks

- [ ] New screen can be assembled mostly from existing components
- [ ] Same action looks identical on every screen
- [ ] Tokens used instead of hard-coded random values
- [ ] Component states all designed, including empty and error
- [ ] A new teammate can build a consistent screen from the kit

## Pitfalls

- Building a huge system before the product exists.
- Components with no usage rules, used wrongly everywhere.
- One-off exceptions on every screen.
- Ignoring accessibility in component states.
- Letting the kit rot while screens evolve separately.

## Example

A shop app system: color tokens, 8px spacing, button/input/card components, list and detail templates.

## Quick tips

- Start simple, test at real size, then polish details.
- Keep source files organized so the next design is faster.
- Ask one honest viewer what they notice first; fix that first.

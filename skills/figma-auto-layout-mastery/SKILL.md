---
name: figma-auto-layout-mastery
description: Master Figma auto layout for responsive components, spacing, and handoff-ready frames.
---

# Figma Auto Layout Mastery

Master Figma auto layout for responsive components, spacing, and handoff-ready frames.

## When to use
- Figma files break when content changes length.
- Components need to resize like real UI.
- Developers receive frames with inconsistent spacing.

## Inputs to gather first
- Existing Figma file and component library.
- Spacing scale and breakpoint targets.
- Handoff expectations from developers.

## Workflow
1. Set direction, gap, and padding from the spacing scale.
2. Use hug, fill, and fixed sizing intentionally per element.
3. Nest auto layout frames instead of absolute positioning.
4. Test components with long, short, and missing content.
5. Name layers so structure reads like the UI.
6. Align auto layout values with design tokens.

## Quality checks
- [ ] Components resize without overlapping content.
- [ ] Spacing values come from the scale, not eyeballing.
- [ ] Long translations do not break buttons or cards.
- [ ] Layer names describe function, not Frame 247.

## Pitfalls
- Absolute positioning inside components.
- Padding invented per component.
- Testing only with perfect sample text.

## Deliverable
Refactored components, spacing audit, and resizing test cases.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.

---
name: figma-workflow
description: Organize Figma files, components, variables, and handoff so a team can find, reuse, and ship designs without chaos.
---

# Figma Workflow

## When to use
- Starting a new product, website, or app design file.
- Cleaning a messy file with duplicated frames and styles.
- Preparing designs for developer handoff or design review.
- Building a reusable component library for repeated screens.

## Workflow
1. Define the job first: platform, screen sizes, audience, and deliverables.
   Common frames: mobile 390x844, tablet 834x1194, desktop 1440x1024.
2. Create pages in a predictable order: Cover, Foundations, Components,
   Flows, Archive. Keep experiments off the main flow page.
3. Set foundations before screens: color variables, text styles, spacing
   scale (4, 8, 12, 16, 24, 32, 48), radius, and shadow tokens.
4. Name variables semantically: `color/text/primary`, `color/bg/surface`,
   `space/md`, not `blue-1` or `gray-final-2`.
5. Build components for repeated UI: buttons, inputs, cards, nav bars.
   Use variants for state (default, hover, pressed, disabled) and size.
6. Use Auto Layout for anything that should resize: padding, gap, and
   alignment instead of manually nudging every element.
7. Name layers by role: `header/nav`, `card/title`, `button/primary`.
   Avoid leaving `Frame 128` and `Rectangle 45` in shared files.
8. Design states, not only happy paths: empty, loading, error, success,
   long text, no image, and offline where relevant.
9. Check responsive behavior by resizing frames and using constraints.
   Test narrow mobile width around 320-360 px as a stress case.
10. Prepare handoff: mark ready frames, add notes for interactions,
    export assets at 1x/2x/3x or SVG, and link the prototype flow.
11. Archive old explorations instead of deleting context reviewers may need.
12. Before sharing, remove personal notes, test data, and unused pages.

## Quality checks
- Every repeated element is a component or clearly justified as one-off.
- Text uses shared styles; no random font sizes differing by 1 px.
- Colors come from variables, including dark-mode values if supported.
- Touch targets are at least 44x44 px on mobile interfaces.
- Body text contrast is at least 4.5:1; large text at least 3:1.
- Frames resize without overlap, clipped labels, or broken Auto Layout.
- A new teammate can find the current flow in under one minute.

## Pitfalls
- Detaching components to fix one screen, then losing future updates.
- Designing only at one perfect width and discovering overflow later.
- Using absolute positioning everywhere, making edits painfully manual.
- Naming files `final`, `final2`, and `really-final` with no status.
- Copying a known brand's interface or artwork instead of designing original UI.
- Forgetting focus states, error text, and keyboard navigation order.

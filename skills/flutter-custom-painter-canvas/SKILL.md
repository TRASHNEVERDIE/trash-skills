---
name: flutter-custom-painter-canvas
description: Draw charts, gauges, and custom visuals in Flutter with CustomPainter, efficient repaint logic, and accessibility semantics.
---

# Flutter Custom Painter Canvas

CustomPainter gives pixel control, but you own layout, repaint triggers, and semantics. Keep paint logic pure and testable.

## When to use

- Line, bar, or pie charts without a heavy charting package
- Progress rings, gauges, signatures, or drawing pads
- Decorative backgrounds and shapes beyond built-in widgets

## Key concepts

- CustomPaint with a CustomPainter delegate
- Canvas drawPath, drawArc, drawCircle, and TextPainter for labels
- shouldRepaint comparing old and new delegate fields
- RepaintBoundary to isolate frequent repaints

## Workflow

1. Define the data model first: values, ranges, colours, and label formatting
2. Compute geometry from Size in paint, never hardcode pixel positions for one screen
3. Implement shouldRepaint by comparing every field that affects the drawing
4. Use TextPainter for axis labels and measure before placing them
5. Wrap frequently animating painters in RepaintBoundary
6. Add Semantics so screen readers announce the chart's key values
7. Golden-test the painter at a few sizes and data extremes

## Quality checks

- Chart renders correctly at small, large, and rotated sizes
- Empty, single-point, and extreme-value data do not crash or overflow
- Repaint happens only when data changes, checked with the performance overlay
- Screen reader output summarises the data meaningfully

## Pitfalls

- Returning true from shouldRepaint unconditionally and repainting every frame
- Allocating Paint objects and paths inside paint on every frame
- Hardcoding coordinates that break on tablets or foldables
- Drawing text with canvas drawParagraph misuse and clipped labels

---
name: pixel-art-basics
description: Draw readable pixel-art sprites with limited palettes, clean clusters, and simple animation frames.
---

# Pixel Art Basics

Pixel art is drawing with decisions: every pixel is placed on purpose. Small canvases
punish clutter and reward strong silhouettes and contrast. Start tiny, zoom out often,
and let the palette do half the storytelling.

## When to use

- You need sprites for a 2D game, avatar, or sticker set.
- Icons must read clearly at 16x16 or 32x32 pixels.
- You want a retro look for a poster or social post.
- A character needs idle, walk, and jump frames.
- Tiles for a platformer or top-down map are on the list.

## Setup and inputs

- A pixel editor (Aseprite, Piskel, or similar) with grid on.
- Canvas size chosen first: 16, 32, or 64 pixels square.
- A palette of 8-16 colors with clear light and dark steps.
- Nearest-neighbor scaling for previews and exports.
- Reference silhouettes, not detailed paintings to copy.

## Workflow

1. **Silhouette first.** Fill the shape in one dark color; if it does not read as the object, redraw the outline before adding detail.
2. **Block big color areas.** Lay flat base colors for skin, clothes, hair, or materials; keep areas large and simple.
3. **Shade with palette steps.** Pick shadow and highlight from your palette ramps; shift hue slightly (cooler shadows, warmer highlights) for life.
4. **Clean clusters.** Remove stray single pixels and jagged doubles on curves; smooth lines use deliberate step patterns.
5. **Add selective outline.** Outline in a darker version of local color, or full dark outline for game sprites that must pop.
6. **Check at 1x size.** View at actual size on a game-like background; fix anything that turns to noise.
7. **Animate economically.** Duplicate the frame, move only what changes: 2-frame idle bob, 4-frame walk, squash on landing.
8. **Export cleanly.** Export PNG at integer scale (2x, 4x) with transparency, and sprite sheets with consistent frame size.

## Worked example

A 32x32 slime: round silhouette, two-tone green body, white eye highlights, darker
bottom for grounding, and a 2-frame squash idle. Cute, readable, and ready to drop into
a game.

## Quality checks

- [ ] Sprite reads at 1x on light and dark backgrounds.
- [ ] Palette stays limited and consistent across the set.
- [ ] No stray pixels, banding, or muddy in-between colors.
- [ ] Animation frames align; feet do not drift between frames.
- [ ] Export uses nearest-neighbor, never blurry scaling.
- [ ] File names and frame sizes are consistent for the engine.

## Pitfalls

- Starting at 256x256 and calling it pixel art; it becomes painting.
- Too many colors, killing the crisp retro feel.
- Pillow shading: outlining every edge with highlight and shadow.
- Copying a photo pixel by pixel instead of simplifying shapes.
- Blurry export scaling in the engine or editor.
- Detailing one sprite for hours before checking the set style.

## Practice drill

Draw the same apple at 16x16, 32x32, and 64x64 with one palette. Notice what detail each
size can carry; that judgment is the core skill.

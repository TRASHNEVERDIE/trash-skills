---
name: godot-shader-language-effects
description: Write Godot shaders for water, outlines, dissolve, and hit-flash effects in 2D and 3D.
---

# Godot Shader Language Effects

Godot's shading language is GLSL-like with built-in uniforms that save boilerplate. Most game effects need only a handful of lines done well.

## When to use

- Sprite needs a hit flash, outline, or dissolve on death
- Water, lava, or force fields need animated surfaces
- Vertex sway for grass, flags, or jelly characters

## Workflow

1. **Pick the shader type**
   canvas_item for 2D, spatial for 3D, particles for GPU particles; the available built-ins differ per type.

2. **Expose artist parameters**
   Use uniform variables with hints (source_color, range) so values tweak in the inspector without editing code.

3. **Animate with TIME sparingly**
   Offset UVs or noise by TIME for flow; remember TIME keeps running in menus unless you drive your own uniform.

4. **Flash via mix, not modulate**
   For hit flash, mix the texture color toward white by a uniform animated from code or AnimationPlayer.

5. **Dissolve with noise threshold**
   Discard fragments where noise texture value is below a progress uniform, adding an edge color band near the threshold.

6. **Watch overdraw and precision**
   Full-screen transparent shaders cost fill rate; test on target hardware and avoid highp where mediump suffices.

## Quality checks

- Effect parameters are tweakable in the inspector with sensible ranges
- Hit flash returns exactly to the original colors
- Dissolve edge band is visible but not wider than the sprite details
- No shader compile errors on the export platform's renderer

## Pitfalls

- Editing the shared material so every enemy flashes at once
- Using TIME in a pause menu effect that should freeze
- Hard-coding colors that clash when art direction changes
- Forgetting alpha scissor, leaving ghost rectangles around sprites

---
name: godot-ui-theme-styling
description: Style Godot Control UI with themes, styleboxes, and font variations for a consistent interface.
---

# Godot Ui Theme Styling

A single Theme resource keeps menus, HUD, and dialogs coherent. Per-node overrides are for exceptions, not the system.

## When to use

- Buttons and panels look inconsistent across menus
- UI must scale across resolutions and aspect ratios
- Hover, pressed, and disabled states need clear feedback

## Workflow

1. **Build one project theme**
   Create a Theme resource, set it as project default, and define Button, Label, Panel, and LineEdit styles there.

2. **Define styleboxes per state**
   Normal, hover, pressed, disabled, and focus styleboxes with corner radius, borders, and content margins.

3. **Set type scale and fonts**
   Assign font sizes by role (title, body, caption) using font variations for bold instead of separate files.

4. **Use containers, not anchors alone**
   VBox, HBox, and Grid containers with separation constants keep layouts intact when text length changes.

5. **Design focus navigation**
   Set focus neighbors for gamepad and keyboard, and make the focus stylebox unmistakable.

6. **Test longest strings**
   Check German-length words, large accessibility font scale, and 4:3 versus ultrawide before shipping.

## Quality checks

- Changing one theme color updates every menu
- Gamepad focus is visible on every interactive element
- No text clips at 150 percent UI scale
- Disabled buttons are readable but clearly inactive

## Pitfalls

- Overriding styles node by node until the theme means nothing
- Fixed pixel sizes that break on a different resolution
- Hover-only affordances with no focus or touch equivalent
- Contrast so low that body text fails on bright backgrounds

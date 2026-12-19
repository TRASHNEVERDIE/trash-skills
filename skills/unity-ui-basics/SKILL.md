---
name: unity-ui-basics
description: Build readable, scalable Unity UI with Canvas, anchors, prefabs, and accessible controls.
---

# Unity UI Basics

Good Unity UI survives different resolutions, long translated text, and gamepad navigation. Design layout with anchors and layout groups instead of dragging elements to one screen size.

## When to use

- Creating menus, HUDs, pause screens, settings, or inventory panels in Unity.
- Fixing UI that breaks at other resolutions or aspect ratios.
- Wiring buttons, sliders, toggles, and text without tangled references.
- Making UI navigable by mouse, touch, and gamepad or keyboard.

## Workflow

1. **Choose canvas mode** — Use Screen Space - Overlay for HUD/menus unless 3D placement is required; set Canvas Scaler to Scale With Screen Size.
   - Pick a reference resolution such as 1920x1080.

2. **Anchor every element** — Anchor corners to the nearest screen edge or centre; use stretch anchors for full-width bars.
   - Test 16:9, 4:3, and ultrawide in the Game view.

3. **Use layout groups** — Vertical/Horizontal Layout Groups plus Content Size Fitter handle menus and lists that grow.
   - Set padding and spacing instead of manual positions.

4. **Make UI prefabs** — Prefab buttons, list rows, and dialogs with consistent fonts, colours, and states.
   - One style change should update the whole game.

5. **Separate view and logic** — UI scripts display values and raise events; gameplay scripts own health, score, and settings data.
   - Avoid buttons directly editing five game objects.

6. **Handle text properly** — Use TextMeshPro, enable auto-sizing cautiously, and leave room for longer words and larger fonts.
   - Test with a long fake translation string.

7. **Support all input** — Set explicit navigation for gamepad, visible focus/selected state, and large enough touch targets (about 44px).
   - Unplug the mouse and complete the menu flow.

8. **Manage screens as states** — Show one primary panel at a time, handle Back/Escape consistently, and pause gameplay input behind modal dialogs.
   - Test opening pause during gameplay and cutscenes.

## Quality checks

- [ ] UI is correct at three aspect ratios and two resolutions.
- [ ] No text overflows, clips, or overlaps at larger font settings.
- [ ] Every control works with mouse/touch and keyboard/gamepad where promised.
- [ ] Buttons have hover, pressed, disabled, and focused states.
- [ ] Opening and closing panels never leaves invisible blockers (raycast targets).

## Pitfalls

- **Fixed pixel positions**: Elements placed for one monitor drift elsewhere; anchors and scaler fix this.
- **Canvas per widget**: Dozens of canvases hurt batching and ordering; group by update frequency.
- **Raycast everything**: Decorative images blocking clicks cause dead buttons; disable Raycast Target on non-interactive art.
- **Colour-only meaning**: Red/green alone fails colour-blind players; add icons, labels, or shapes.
- **Hard-coded strings**: Text baked into prefabs blocks localisation; use keys or at least central strings.

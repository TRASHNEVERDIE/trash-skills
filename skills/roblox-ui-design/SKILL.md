---
name: roblox-ui-design
description: Design Roblox HUDs and menus that work well on mobile, PC, and console.
---

# Roblox UI Design

Use this skill when building HUDs, menus, shops, inventories, and dialogs
for your own Roblox game. The goal is UI that is readable on a small phone,
comfortable with a mouse, and navigable with a gamepad.

## When To Use

- Creating a main menu, HUD, shop, settings screen, or reward popup.
- Fixing UI that overlaps, clips, or is too small on mobile.
- Adding controller navigation and safe-area handling.
- Making a consistent visual style across screens.

## Design Principles

- One primary action per screen. Make it the biggest, clearest button.
- Keep critical HUD elements away from screen edges and thumb zones.
- Use a limited palette: background, surface, accent, warning, success.
- Pair color with icons or text; never rely on color alone.
- Keep text short. Players scan; they do not read paragraphs mid-game.

## Layout Workflow

1. List every element the screen needs and rank by importance.
2. Sketch at phone size first, then check desktop scaling.
3. Use scale-based sizing with sensible minimum sizes via constraints.
4. Anchor corners deliberately: top-left status, top-right settings, etc.
5. Group related controls in frames with consistent padding.
6. Test with the Studio device emulator at several aspect ratios.

## Sizing And Scaling

- Prefer `UDim2` scale for layout, offset only for fine details.
- Add `UISizeConstraint` so buttons never shrink below tap targets.
- Aim for tap targets around 44 pixels or larger on touch devices.
- Use `UIAspectRatioConstraint` for icons and square slots.
- Use `UIListLayout` and `UIGridLayout` instead of hand-placing lists.
- Respect `GuiService` safe insets and the top bar area.

## Typography

- Pick one display font for headings and one readable font for body text.
- Enable text scaling carefully; test longest realistic strings.
- Keep contrast high against busy 3D backgrounds with panels or strokes.
- Left-align body text; center only short labels and titles.
- Show numbers with consistent formatting, for example `1,250` coins.

## Interaction States

Every button needs clear states:

- Default: readable and obviously tappable.
- Hover or focus: slight scale, stroke, or brightness change.
- Pressed: immediate feedback within a frame or two.
- Disabled: dimmed, with a reason shown when tapped if possible.
- Loading: spinner or progress text for purchases and saves.

Use `TweenService` for short, snappy transitions around 0.15 to 0.3 seconds.
Avoid long animations that block input or annoy repeat players.

## Mobile, PC, And Console

- Detect input type and adjust hints: tap, click, or controller button.
- Do not place essential buttons under the mobile jump button area.
- Support gamepad selection with `GuiService.SelectedObject` flows.
- Ensure menus can be closed with an obvious button and a key or pad input.
- Test with touch controls enabled in Studio, not only with a mouse.

## HUD Guidance

- Show only what changes decisions: health, currency, objective, timer.
- Move secondary info into menus players open intentionally.
- Use icons plus numbers for currency and resources.
- Flash or pulse an element briefly when its value changes.
- Keep damage feedback readable without covering the whole screen.

## Shop And Inventory Patterns

- Show price, ownership, and equipped state on every item card.
- Confirm expensive purchases; make accidental taps hard.
- Sort or filter long lists; search helps once items pass a few dozen.
- Show what an item does before purchase, not only after.
- Handle insufficient funds with a clear message, not a silent failure.

## Accessibility

- Offer UI scale and effects intensity settings when feasible.
- Avoid flashing patterns and tiny low-contrast text.
- Provide subtitles or text equivalents for important audio cues.
- Make sure colorblind players can still distinguish teams and rarities.

## Quality Checks

- Readable at the smallest supported phone resolution.
- No overlapping elements at ultrawide and narrow aspect ratios.
- Every screen has a visible way back or close.
- Buttons respond instantly and cannot be double-fired accidentally.
- Text fits with the longest player names and largest numbers.
- Controller-only navigation can reach every essential control.

## Common Pitfalls

- Designing only at desktop resolution, then shrinking for mobile.
- Pixel-perfect offset layouts that break on other screens.
- Too many fonts, gradients, and competing accent colors.
- Hiding critical information behind hover, which touch lacks.
- Popups stacking on popups with no queue or priority.
- Forgetting the top bar, chat, and mobile controls occupy space.

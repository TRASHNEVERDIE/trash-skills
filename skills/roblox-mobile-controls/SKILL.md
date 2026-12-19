---
name: roblox-mobile-controls
description: Design mobile controls and UI for your own Roblox Studio game that work on small touchscreens.
---

# Roblox Mobile Controls

Design touch-first, then verify keyboard/gamepad still feel good. Big targets, safe areas, no hover-only actions.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Making your game playable on phones and tablets
- Designing touch buttons, joystick behavior, and HUD layout
- Testing UI scale, safe areas, and performance on mobile

## Workflow

1. Inventory actions: move, jump, interact, attack, ability, menu; each needs touch button ~44-60px+ with clear icon/label.
2. Layout: Scale sizing, UIAspectRatioConstraint/UISizeConstraint, corner-anchored HUD, clear center, respect GuiService:GetGuiInset/topbar.
3. Context buttons: show interact/ability only when relevant; ContextActionService binds touch+keyboard+gamepad together.
4. Camera: test default touch modes; sensitivity/zoom settings if camera-heavy; avoid precise multi-touch beyond two thumbs.
5. Readability: minimum font sizes, high contrast, no tiny inventory/trade/dialogue targets; test smallest phone in device emulator.
6. Performance: parts/shadows/particles/UI updates budgeted for low-end phones; respect graphics quality.
7. Input differences: no hover-only explanations, no right-click-only actions, drag needs tap alternative.
8. Testing: device emulator plus real device if possible; notch areas, one-handed reach for frequent buttons.
9. Settings: button size/opacity, left-handed swap if action-heavy, vibration toggle.

### ContextActionService touch button (sketch)

```luau
ContextActionService:BindAction('Interact', function(_, state)
  if state == Enum.UserInputState.Begin then tryInteract() end
end, true, Enum.KeyCode.E, Enum.KeyCode.ButtonX)
ContextActionService:SetTitle('Interact', 'Talk')
ContextActionService:SetPosition('Interact', UDim2.new(1,-90,1,-160))
```

## Quality checks

- [ ] Every core action reachable with two thumbs on small phone
- [ ] HUD avoids topbar, joystick, jump button
- [ ] Text readable, tap targets forgiving
- [ ] No hover/right-click-only functionality
- [ ] Performs acceptably on low graphics
- [ ] Device emulator passed at small/large phone sizes

## Pitfalls

- Designing at desktop resolution, shrinking for mobile
- Buttons under jump/joystick area
- Tiny inventory/trade buttons causing mis-taps/scams
- Three simultaneous touches for basic combat
- Fixed Offset sizing breaking aspect ratios
- Ignoring performance until mobile players lag out

---
name: roblox-controller-support
description: Add gamepad/controller support to your own Roblox Studio game with focus navigation and sensible bindings.
---

# Roblox Controller Support

Controller support is bindings plus UI focus. If menus cannot be navigated with D-pad/stick, the game is not controller-ready.

Scope: for your own Roblox Studio game only. The server decides anything affecting currency, items, health, progress, or other players; the client handles presentation and input intent.

## When to use

- Supporting Xbox/gamepad players in your own game
- Binding actions, menu navigation, and camera/aim assist
- Testing focus order and prompts per input device

## Workflow

1. Bind with ContextActionService/UserInputService: X interact, B back, Y inventory, bumpers abilities, triggers attack/vehicle.
2. UI focus: GuiService.SelectedObject on menu open, NextSelectionUp/Down/Left/Right for grids, visible highlight stroke.
3. Prompts match last input device via UserInputService.LastInputTypeChanged; swap icons/text accordingly.
4. Aim/camera: right-stick sensitivity, mild aim assist if fair, deadzone via built-in thumbstick behavior.
5. Menus: all openable/closable by controller, sliders D-pad adjustable, text entry uses platform keyboard.
6. Vehicle/combat: triggers accelerate/brake or attack/block; test trigger + steering simultaneously.
7. Back consistency: B goes back one level, never confirms purchases; purchases need deliberate selection.
8. Testing: gamepad emulator/real controller; full loop and every menu without mouse/keyboard.
9. Settings: sensitivity, invert Y, vibration toggle, remapping if scope allows.

### Opening menu with focus (client sketch)

```luau
local function openMenu(frame, firstButton)
  frame.Visible = true
  GuiService.SelectedObject = firstButton
end
local function closeMenu(frame)
  frame.Visible = false
  GuiService.SelectedObject = nil
end
```

## Quality checks

- [ ] Full loop and every menu work with controller alone
- [ ] Focus highlight visible, moves predictably
- [ ] Prompts match last-used device
- [ ] B/back consistent, never confirms purchases
- [ ] Sensitivity/invert options for camera-heavy games
- [ ] No mouse-only core interactions remain

## Pitfalls

- Menus opening with no SelectedObject, trapping players
- Focus order jumping randomly across grid
- Keyboard prompts shown to gamepad players
- Aim tuned only for mouse
- Sliders/dropdowns not D-pad adjustable
- Forgetting to clear SelectedObject on close

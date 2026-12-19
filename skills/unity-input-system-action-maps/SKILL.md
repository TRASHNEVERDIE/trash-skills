---
name: unity-input-system-action-maps
description: Configure Unity's Input System with action maps, bindings, rebinding, and device switching for keyboard, gamepad, and touch.
---

# Unity Input System Action Maps

Configure Unity's Input System with action maps, bindings, rebinding, and device switching for keyboard, gamepad, and touch.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- You need rebindable controls and gamepad support in your own game.
- Input code is scattered with legacy Input.GetKey calls.
- Menus and gameplay need different control schemes.

## Inputs to gather

- Full action list: move, jump, attack, pause, UI navigate
- Supported devices and default bindings per device
- Accessibility needs: remapping, hold vs. toggle, sensitivity

## Workflow

1. **Define actions, not keys.** Create an Input Actions asset with semantic actions (Jump, Interact) grouped into maps (Gameplay, UI).
2. **Bind per device.** Add keyboard/mouse, gamepad, and touch bindings with composite bindings for WASD/stick movement.
3. **Switch maps by context.** Enable UI map and disable Gameplay map in menus so inputs never leak through.
4. **Handle device changes.** Listen for control scheme changes and swap button prompts in the UI automatically.
5. **Implement rebinding safely.** Use interactive rebinding with cancel, duplicate detection, and save overrides to PlayerPrefs/JSON.
6. **Add accessibility options.** Offer toggle/hold alternatives, deadzone and sensitivity sliders, and one-handed layouts where feasible.
7. **Test disconnects.** Unplug the gamepad mid-game and confirm pause/prompt behavior instead of frozen input.

## Quality checks

- [ ] Every action works on keyboard and gamepad with correct prompts.
- [ ] Rebindings persist across restarts and can be reset to defaults.
- [ ] No gameplay input fires while a menu is open.
- [ ] Analog movement has sane deadzones and no drift.

## Pitfalls

- Hard-coding KeyCodes alongside the new system, causing double input.
- Forgetting to enable/disable action maps on scene changes.
- Letting two actions share one binding with no warning.
- Testing only with the developer's controller.

**Deliverable:** An Input Actions asset, rebinding UI, and device-aware prompt system.

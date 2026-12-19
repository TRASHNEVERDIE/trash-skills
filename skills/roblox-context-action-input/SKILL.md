---
name: roblox-context-action-input
description: Bind abilities across keyboard, gamepad, and touch with ContextActionService.
---

# Roblox Context Action Input

Bind abilities across keyboard, gamepad, and touch with ContextActionService.

## When to use

Use ContextActionService when one action needs many input types with priority handling.

- Abilities with keybinds players can rebind.
- Context actions that change near interactables.
- Mobile buttons created only when relevant.

## Workflow

1. Bind actions with BindAction at a priority matching context layers.
2. Create touch buttons via the same binding for mobile parity.
3. Unbind actions when context ends: menus, vehicles, death.
4. Show current binding in UI using GetButton or input labels.
5. Handle gamepad buttons and thumbstick directions explicitly.
6. Debounce rapid toggles in the action handler.
7. Let players rebind keys and save bindings in their profile.
8. Test every action on keyboard, controller, and touch emulator.

## Quality checks

- Every ability works on all three input types.
- Context actions never fire while typing in chat or menus.
- Rebound keys persist between sessions.
- Touch buttons appear and disappear with context.

## Pitfalls

- Binding without unbinding leaks actions across contexts.
- Priority collisions make the wrong action fire.
- Hardcoded key labels lie after rebinding.
- Touch buttons overlapping HUD controls block gameplay.

## Server authority

Input is captured on the client; the resulting action request is validated on the server.

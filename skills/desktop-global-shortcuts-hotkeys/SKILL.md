---
name: desktop-global-shortcuts-hotkeys
description: Register desktop global shortcuts that work system-wide without stealing keys other apps and users depend on.
---

# Desktop Global Shortcuts Hotkeys

Global hotkeys are a shared resource. Choose uncommon combinations, make them configurable, and handle registration failure gracefully.

## When to use

- Summoning a launcher, notes, or screenshot tool from anywhere
- Media or recording controls while another app has focus
- Accessibility shortcuts for frequent actions

## Key concepts

- Electron globalShortcut or Tauri global-shortcut plugin
- Conflict detection when registration returns false
- User-configurable bindings stored in settings
- Unregistering on quit and during shortcut recording UI

## Workflow

1. Pick default combinations unlikely to collide with OS or popular app shortcuts
2. Attempt registration and detect failure instead of assuming success
3. Let users rebind or disable every global shortcut in settings
4. Suspend existing shortcuts while the user records a new combination
5. Show the active binding in menus and tooltips so it is discoverable
6. Unregister all shortcuts on quit and on settings change
7. Test conflicts with common apps and OS shortcuts on each platform

## Quality checks

- Shortcut works when the app is unfocused and minimised
- Conflicts are reported with a path to rebind
- Rebinding takes effect immediately without restart
- No shortcut remains registered after the app quits

## Pitfalls

- Hardcoding a common combination like Ctrl+Shift+P globally
- Failing silently when registration is refused
- Triggering actions with no visual feedback when the app is hidden
- Forgetting that some combinations are reserved by the operating system

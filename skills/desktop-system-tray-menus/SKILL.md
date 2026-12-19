---
name: desktop-system-tray-menus
description: Add system tray or menu-bar presence to desktop apps with status icons, context menus, and background behaviour users control.
---

# Desktop System Tray Menus

Tray apps live or die on trust: clear status, easy quit, and no surprise background activity. Platform conventions differ between Windows, macOS, and Linux.

## When to use

- Background sync, chat, or utility apps with tray presence
- Quick actions and status without opening the main window
- Minimise-to-tray behaviour with user preference

## Key concepts

- Tray icon with template images for macOS menu bar
- Context menus with checked and disabled states
- Notifications versus silent badge updates
- Launch-at-login registration per platform

## Workflow

1. Decide what the tray is for: status, quick actions, or both, and keep the menu short
2. Provide Open, key actions, preferences, and Quit in predictable positions
3. Reflect real state in the icon or tooltip; never show stale status
4. Make minimise-to-tray and launch-at-login opt-in settings
5. Handle single-instance behaviour so tray clicks focus the existing window
6. Test on each platform: menu bar, system tray, and Linux variants differ
7. Ensure quitting from the tray fully exits background work

## Quality checks

- Tray menu actions work whether the main window is open or closed
- Status icon matches actual connection or sync state
- Quit fully terminates the process and helpers
- Users can disable tray and autostart behaviour

## Pitfalls

- Hiding the only quit path in a tray menu users cannot find
- Autostarting without asking
- Showing notifications for events the user muted in the main app
- Assuming Linux tray support is uniform across desktops

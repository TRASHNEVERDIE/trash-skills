---
name: android-app-basics
description: Build, sign, and test a simple Android app and produce a release-ready APK or AAB.
---

# Android App Basics

Start with one screen that does one job well: a notes app, price calculator, or game
companion. Kotlin with Android Studio is the standard path; keep version one tiny.

## When to use

- Turning an idea into an installable Android app
- Learning activities, layouts, and local storage
- Preparing a signed build to share or publish
- Debugging crashes on a real phone

## Workflow

1. **Install Android Studio.**
   Use the bundled JDK and SDK; create an emulator matching a common budget phone.
2. **Create a minimal project.**
   Empty template, one activity, sensible package name you own.
3. **Build one screen first.**
   Layout, input, button, result; hard-code data before adding storage.
4. **Handle lifecycle.**
   Save state so rotation or backgrounding does not erase user input.
5. **Add local storage.**
   Preferences for settings, Room or SQLite for lists; never store secrets in plain
   text.
6. **Request permissions sparingly.**
   Ask only when needed, explain why, and work gracefully if denied.
7. **Test on a real device.**
   USB debugging on your own phone; test offline, low battery, and small screens.
8. **Create a signing keystore.**
   Generate once, back it up securely offline; losing it blocks future updates.
9. **Build release AAB or APK.**
   Enable shrinking, bump version codes, test the exact release file.

## Quality checks

- [ ] Release build installs cleanly and upgrades over the previous version
- [ ] App works offline for its core feature
- [ ] No crash on rotation, back button, or empty input
- [ ] Keystore backed up in two safe places, never in Git

## Pitfalls

- Committing keystore or passwords to a public repository
- Requesting permissions the app does not need
- Testing only on a flagship emulator, not a low-RAM phone
- Shipping debug builds to users

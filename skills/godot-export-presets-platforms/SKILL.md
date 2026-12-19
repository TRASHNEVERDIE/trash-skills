---
name: godot-export-presets-platforms
description: Configure Godot export presets for Windows, Linux, Android, and web with signing, icons, and feature tags.
---

# Godot Export Presets Platforms

Configure Godot export presets for Windows, Linux, Android, and web with signing, icons, and feature tags.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Exports fail or produce builds missing resources.
- Each platform needs different settings, icons, and permissions.
- You ship updates and need reproducible build steps.

## Inputs to gather

- Target platforms and minimum OS versions
- Signing keys, package names, and store requirements
- Platform-specific features: ads, IAP, controllers

## Workflow

1. **Install matching export templates.** Templates must match the exact Godot version; automate download in CI.
2. **One preset per platform-channel.** Separate debug, release, and store presets; name them clearly.
3. **Set identity fields.** Application name, package ID, version code/name, and icons per platform before first release.
4. **Trim included resources.** Export filters exclude editor-only folders; check PCK size after each content drop.
5. **Use feature tags.** OS.has_feature checks for platform code paths instead of scattered OS name strings.
6. **Test on real devices.** Android and web builds behave differently; keep one low-end test device.
7. **Script the build.** Headless export commands in a script/CI so releases are one command, not editor clicking.

## Quality checks

- [ ] A clean machine can reproduce the release build from the script.
- [ ] Version codes increase monotonically for store uploads.
- [ ] No debug keys or test ads in release presets.
- [ ] Build size and startup time checked per platform.

## Pitfalls

- Exporting with templates from a different Godot version.
- Losing the Android keystore and being unable to update the app.
- Shipping with default Godot icon and package name.
- Testing only the editor play button, never an export.

**Deliverable:** Versioned export presets plus a one-command release build script.

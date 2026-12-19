---
name: unreal-cooking-packaging-builds
description: Cook and package Unreal projects for target platforms with build configurations, pak files, and patch planning.
---

# Unreal Cooking and Packaging Builds

Cook and package Unreal projects for target platforms with build configurations, pak files, and patch planning.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Packaged builds miss assets or crash where editor play worked.
- Build times balloon and nobody knows which config to ship.
- Patches and DLC need a plan before release.

## Inputs to gather

- Target platforms and store requirements
- Build configuration: Development vs. Shipping
- Content size, DLC, and patch expectations

## Workflow

1. **Fix cook warnings first.** Missing references and redirectors become runtime bugs; clean them before packaging.
2. **Choose configuration deliberately.** Shipping strips console and debug; Development for QA builds.
3. **Audit included content.** Cook only referenced maps/assets; check pak size breakdown per folder.
4. **Set project identity.** Version, company, icons, and splash per platform before first submission.
5. **Automate with BuildCookRun.** Command-line UAT scripts so builds are reproducible outside the editor.
6. **Test the packaged build.** Install on a clean machine/device; editor success proves nothing.
7. **Plan patching early.** Chunk IDs and DLC structure decided before launch if updates are expected.

## Quality checks

- [ ] Packaged build boots to menu on a clean target device.
- [ ] Cook log has zero errors and reviewed warnings.
- [ ] Build script reproduces the release from a fresh checkout.
- [ ] Save games from previous version load or migrate safely.

## Pitfalls

- Shipping a Development build with console commands enabled.
- Assets referenced only by string paths excluded from cook.
- One giant pak making every patch a full redownload.
- Testing only PIE and discovering packaging bugs at submission.

**Deliverable:** A scripted cook/package pipeline with clean logs and device-tested builds.

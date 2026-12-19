---
name: unity-addressables-asset-loading
description: Use Unity Addressables for downloadable content, memory control, and build size management.
---

# Unity Addressables Asset Loading

Use Unity Addressables for downloadable content, memory control, and build size management.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Builds are huge and patches redownload everything
- Memory spikes from loading whole scenes
- Asset references break between builds

## Workflow
1. **Group by delivery** — Local core, remote DLC, and per-level groups with separate update cadence.
   Verify this step in a playable build or simulation before moving on.
2. **Load and release discipline** — Every load has a matching release; track handles, not just objects.
   Verify this step in a playable build or simulation before moving on.
3. **Labels for batch loading** — Load a level's assets by label, show progress, then activate the scene.
   Verify this step in a playable build or simulation before moving on.
4. **Memory profiling** — Profile before and after loads; watch for leaked handles keeping bundles alive.
   Verify this step in a playable build or simulation before moving on.
5. **Catalog updates** — Remote catalogs let content change without a new binary, with version checks.
   Verify this step in a playable build or simulation before moving on.
6. **Fallbacks** — Missing or failed downloads show retry UI, never a frozen loading screen.
   Verify this step in a playable build or simulation before moving on.
7. **Build layout analysis** — Use analyze rules to find duplicated assets across bundles.
   Verify this step in a playable build or simulation before moving on.
8. **Test on device** — Editor behavior hides bundle issues; test player builds with real network throttling.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Patches download only changed groups
- [ ] Memory returns to baseline after unloading
- [ ] Failed downloads recover gracefully
- [ ] No duplicated assets across bundles

## Pitfalls
- Loading everything at startup anyway
- Releasing handles still in use
- Remote content with no version check
- Testing only in the editor

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

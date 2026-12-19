---
name: roblox-collectionservice-tag-systems
description: Drive behaviors like hazards, checkpoints, and interactables with CollectionService tags.
---

# Roblox Collectionservice Tag Systems

Drive behaviors like hazards, checkpoints, and interactables with CollectionService tags.

## When to use

Use tags when level designers place many similar objects and each should gain behavior without hand-wired scripts.

- Lava, kill bricks, bounce pads, and moving platforms.
- Checkpoints, spawn pads, and collectible spawners.
- Objects needing cleanup when removed from the world.

## Workflow

1. Define a tag registry module listing tag names and their config attributes.
2. Tag instances in Studio; store per-instance tuning in attributes.
3. On the server, connect `GetInstanceAddedSignal(tag)` and process existing tagged instances.
4. Attach one behavior component per instance and store its connections for cleanup.
5. On `GetInstanceRemovedSignal`, disconnect and destroy component state.
6. Validate tagged instances have required children (e.g. a HumanoidRootPart target) before use.
7. Keep components small: one tag, one responsibility.
8. Test by duplicating a tagged object in Studio and confirming it just works.

## Quality checks

- Adding a tagged part at runtime activates behavior with no restart.
- Removing it leaves no orphaned connections or errors.
- Designers can retune via attributes without touching code.
- Tag names live in one registry, not scattered string literals.

## Pitfalls

- Tagging thousands of parts with per-frame loops destroys performance.
- Forgetting the removed-signal cleanup leaks connections.
- Client-side tags do not replicate the same way; decide ownership early.
- Overlapping tags on one instance need a defined priority.

## Server authority

Tag-driven hazards and rewards still resolve damage and grants on the server, never on touch alone from a client.

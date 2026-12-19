---
name: roblox-module-dependency-circular-breaks
description: Break circular ModuleScript dependencies with interfaces, events, and lazy loading.
---

# Roblox Module Dependency Circular Breaks

Circular requires produce nil modules and Heisenbugs. Restructure, do not workaround.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Systems require each other and load order matters
- A module returns nil intermittently
- Refactoring a growing codebase
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Map the dependency graph.** List requires per module; cycles become visible immediately.
   Test it with two Studio players so replication gaps show up immediately.
2. **Extract shared types and config.** Common data moves to a leaf module both sides can require.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Invert with events.** Module A fires an event; B listens. Neither requires the other.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Use a service locator sparingly.** Central registry resolves late-bound dependencies at runtime, documented clearly.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Lazy-require inside functions.** As a last resort, require at call time after all modules loaded.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Enforce layering.** Data, then systems, then UI; lower layers never require upper ones.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Require graph has no cycles.
- Load order no longer affects behavior.
- New modules slot into a clear layer.
- Nil-module errors disappear from logs.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Fixing cycles by duplicating code in both modules.
- Global _G tables as a dependency dump.
- Lazy requires everywhere, hiding the real structure.
- UI modules required by server systems.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

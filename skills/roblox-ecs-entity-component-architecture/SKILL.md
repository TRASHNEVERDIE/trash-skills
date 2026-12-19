---
name: roblox-ecs-entity-component-architecture
description: Structure large Luau simulations with entities, components, and systems instead of per-object scripts.
---

# Roblox ECS Entity Component Architecture

ECS pays off when hundreds of similar objects update every frame. It hurts when used for three unique bosses.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Simulating crowds, projectiles, crops, or machines at scale
- Per-object scripts are duplicating the same update logic
- You need to query 'all entities with Health and Position' fast
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Define components as plain data.** Health, Velocity, Team as simple tables in parallel arrays keyed by entity id.
   Test it with two Studio players so replication gaps show up immediately.
2. **Keep entities as ids.** An integer id plus component stores; avoid a metatable object per entity in hot loops.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Write systems as functions.** MovementSystem(dt) iterates only entities owning the components it needs, in a fixed order.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Use archetype or sparse sets.** Group entities by component signature so iteration skips empty slots without branching.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Buffer structural changes.** Queue spawns/destroys and apply them between systems, never mid-iteration.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Bridge to Instances sparingly.** Sync transforms to Parts in one render system; keep gameplay state in components, not attributes.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Frame time stays flat as entity count doubles in a stress test.
- Adding a component does not require editing unrelated systems.
- Destroying entities mid-frame never skips a neighbor's update.
- Server owns authoritative components; clients only render replicated state.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Building ECS for a handful of bespoke NPCs that plain modules handle better.
- Storing component data inside Parts and reading properties in the hot loop.
- Letting systems mutate each other's components without an ordering contract.
- Replicating every component change instead of only visible state.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

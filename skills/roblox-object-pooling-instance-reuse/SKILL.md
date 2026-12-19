---
name: roblox-object-pooling-instance-reuse
description: Pool frequently spawned Instances like projectiles and effects to avoid allocation hitches.
---

# Roblox Object Pooling Instance Reuse

Creating and destroying Instances in combat causes GC and replication churn. Pool them.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Projectiles, hit effects, damage numbers spawn constantly
- Frame hitches during intense fights
- Mobile memory pressure
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Pre-create pool at load.** Warm pools during loading so first fight does not hitch.
   Test it with two Studio players so replication gaps show up immediately.
2. **Reset state on checkout.** Position, velocity, transparency, attributes reset in one function.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Return instead of destroy.** Expired objects disable, hide, and go back to the pool.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Cap pool growth.** Beyond max size, destroy extras; unbounded pools leak memory.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Separate client and server pools.** Visual-only effects pool on client; authoritative projectiles pool on server.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Audit pool hit rate.** Log pool misses; frequent misses mean pool too small.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Combat spawns cause no allocation hitches.
- Pooled objects never retain previous state.
- Pool size stabilizes under sustained load.
- Memory returns to baseline after fights.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Resetting state incompletely, ghost effects from last use.
- Pooling unique objects that spawn once.
- Server replicating pooled visuals that could be client-only.
- Unbounded pool growth over long sessions.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

---
name: roblox-particle-emitter-budgeting-mobile
description: Budget particle emitters so effects look rich on desktop and survive on low-end mobile.
---

# Roblox Particle Emitter Budgeting Mobile

Particles are the first thing that melts mobile GPUs. Budget them like currency.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Effects-heavy combat or celebration moments
- Mobile players report frame drops in fights
- Many players trigger effects simultaneously
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Count worst-case particles.** Emitters times rate times lifetime, multiplied by max simultaneous players.
   Test it with two Studio players so replication gaps show up immediately.
2. **Scale by device tier.** Detect graphics quality and reduce rate, size, or disable secondary emitters.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Prefer flipbooks over counts.** One animated sprite reads as rich as twenty plain particles.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Cap concurrent emitters.** A global effect budget queues or drops low-priority effects when saturated.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Reuse emitter templates.** Clone from templates instead of building properties at runtime per effect.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Test on low-end settings.** Studio device emulation at lowest quality is the floor your budget must pass.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Worst-case fight holds target fps on low-end emulation.
- Effects remain readable at reduced particle counts.
- No single ability can exhaust the whole budget.
- Particle counts stay bounded with a full server casting.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Tuning effects only on a high-end desktop.
- Lifetime and rate both high, multiplying silently.
- Emitting from every projectile every frame.
- No cap when 20 players celebrate at once.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

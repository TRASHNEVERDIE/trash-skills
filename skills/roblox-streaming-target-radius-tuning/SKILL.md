---
name: roblox-streaming-target-radius-tuning
description: Tune StreamingEnabled radius and target positions for large maps without pop-in or hitches.
---

# Roblox Streaming Target Radius Tuning

Streaming trades memory for pop-in. Radius tuning decides which side players notice.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Open world or large map with StreamingEnabled
- Players see buildings pop in
- Memory limits on mobile
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Measure part density by region.** Dense cities need smaller radius than empty plains for equal memory.
   Test it with two Studio players so replication gaps show up immediately.
2. **Set StreamingMinRadius carefully.** Too small causes visible pop-in at sprint speed; test at max movement speed.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Use streaming target overrides.** Cutscenes and spectating set target position so the right area loads.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Tag critical instances persistent.** Quest NPCs and doors use ModelStreamingMode Persistent where justified.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Preload around teleports.** Request stream around destination before moving the player.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Watch memory on mobile.** Track client memory in dense areas against device limits.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- No visible pop-in at maximum movement speed.
- Mobile memory stays under limits in the densest city.
- Teleport destinations are loaded on arrival.
- Persistent models are few and justified.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- One radius for the whole map regardless of density.
- Marking everything persistent, defeating streaming.
- Forgetting spectate and cutscene targets.
- Testing streaming only at walk speed.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

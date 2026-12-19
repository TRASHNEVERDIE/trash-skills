---
name: roblox-cutscene-timeline-skipping
description: Build cutscenes on a timeline that supports skipping, multiplayer sync, and clean cleanup.
---

# Roblox Cutscene Timeline Skipping

A cutscene that cannot be skipped or desyncs a party becomes the most hated part of your game.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Story moments with camera moves and dialogue
- Party members should stay in sync
- Repeat players want to skip
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Author beats on a timeline.** Camera keyframes, dialogue lines, and animations scheduled by timestamp in data.
   Test it with two Studio players so replication gaps show up immediately.
2. **Decide skip rules.** Solo: instant skip. Party: vote or leader skip, with all clients jumping to end state.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Lock input, not the player.** Disable movement input during the scene; keep character anchored safely server-side.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Make end state idempotent.** Skipping applies the same world changes as watching: doors open, NPCs moved, flags set.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Clean up on interruption.** Death, leaving, or teleport mid-scene restores camera and controls.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Preload assets.** Animations and sounds load before the trigger so beats do not pop in late.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Skipping produces identical world state to watching fully.
- All party members exit the cutscene together.
- Camera and controls always restore, even on death mid-scene.
- Second playthrough skip is available immediately.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Chaining wait() calls with no skip path.
- Client-only world changes that other players never see.
- Leaving the camera scriptable after an error.
- Triggering the cutscene repeatedly on re-enter.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

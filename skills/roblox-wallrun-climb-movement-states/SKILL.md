---
name: roblox-wallrun-climb-movement-states
description: Implement wall-running and climbing as movement states with stamina and surface rules.
---

# Roblox Wallrun Climb Movement States

Parkour states need clear entry conditions or players stick to every wall.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Parkour, ninja, or superhero movement kits
- Walls marked climbable or all surfaces allowed
- Stamina limits vertical movement
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Detect wall contact by raycast.** Side raycasts during airborne movement find runnable walls and their normal.
   Test it with two Studio players so replication gaps show up immediately.
2. **Require approach angle and speed.** Wall-run starts only when moving roughly parallel to the wall above a speed threshold.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Tilt camera and character.** Roll camera slightly toward the wall; orient character to wall normal.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Drain stamina, allow wall-jump.** Stamina caps duration; jumping pushes away from wall with preserved momentum.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Climb with surface checks.** Climbing requires climbable material or tag; movement speed slower than running.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Validate vertical gain server-side.** Server tracks height gained per stamina pool to reject fly-like abuse.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Wall-run triggers only at proper angle and speed.
- Stamina exhaustion drops the player predictably.
- Wall-jump chains between parallel walls work.
- Climbing only works on marked surfaces.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Sticking to walls while standing still.
- Client-declared climbing on any surface.
- Camera roll that nauseates instead of informing.
- No stamina, making walls infinite elevators.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

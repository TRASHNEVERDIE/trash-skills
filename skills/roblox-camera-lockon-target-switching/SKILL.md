---
name: roblox-camera-lockon-target-switching
description: Implement lock-on targeting with target switching, range checks, and camera smoothing.
---

# Roblox Camera Lockon Target Switching

Lock-on quality decides whether combat feels fair. Switching rules matter as much as tracking.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Melee or ranged combat benefits from target lock
- Multiple enemies cluster around the player
- Gamepad and mobile need lock-on most
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Score candidate targets.** Weight screen-center distance, world distance, and line of sight; pick the best score.
   Test it with two Studio players so replication gaps show up immediately.
2. **Switch with flick input.** Stick flick or Tab cycles to the next target in that screen direction.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Break lock fairly.** Range, line-of-sight loss beyond a grace period, or target death releases lock.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Smooth the camera.** Lerp camera focus toward a point between player and target; cap angular speed.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Keep character facing honest.** Character faces target while locked; movement becomes strafing relative to target.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Validate hits independently.** Lock-on is a client camera aid; server still validates range and facing for damage.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Lock picks the enemy nearest screen center, not merely nearest player.
- Switching cycles predictably through visible enemies.
- Lock releases cleanly on target death with no camera snap.
- Camera never clips through walls while tracking.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Locking through walls with no line-of-sight check.
- Instant camera snaps that disorient players.
- Letting lock-on extend weapon range beyond design.
- Forgetting mobile: no hover means lock button must be explicit.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

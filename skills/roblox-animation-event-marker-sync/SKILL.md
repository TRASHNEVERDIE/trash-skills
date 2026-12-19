---
name: roblox-animation-event-marker-sync
description: Sync gameplay events to animation markers so hits, sounds, and effects land on the right frame.
---

# Roblox Animation Event Marker Sync

Markers tie code to the animator's intent. Guessing timings with wait() drifts.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Footsteps, swings, and casts trigger at specific frames
- Multiple animations share event names
- Animation speed changes with stats
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Name markers by event.** Footstep, HitActive, CastRelease: consistent names across all tracks.
   Test it with two Studio players so replication gaps show up immediately.
2. **Connect GetMarkerReachedSignal.** Server or client connects per track; disconnect when the track stops.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Keep authority straight.** Client markers drive sound and effects; server timing drives damage windows.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Handle speed scaling.** Marker timing scales with track speed automatically; wait-based timing does not.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Fallback if marker missing.** Log a warning in Studio when an expected marker is absent from a track.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Pool connections.** Reuse track objects where possible instead of reconnecting every play.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Hit effects align with the visual swing at any animation speed.
- Footstep sounds match ground contact frames.
- Missing markers are caught in Studio, not by players.
- No leaked connections after hundreds of animation plays.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Using task.wait to guess when a swing lands.
- Dealing damage from a client marker signal.
- Reconnecting marker signals every play without disconnecting.
- Renaming markers in animations without updating code.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

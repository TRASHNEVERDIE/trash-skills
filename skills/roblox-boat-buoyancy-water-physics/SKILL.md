---
name: roblox-boat-buoyancy-water-physics
description: Implement boat buoyancy with sample points, drag, and wave response.
---

# Roblox Boat Buoyancy Water Physics

Boats need to float like boats: pitch, roll, and settle, not hover like platforms.
This playbook is for your own Roblox game, with the server as the authority for anything that affects other players, currency, or saved progress.

## When to use

- Boats, rafts, or floating bases on water
- Waves or bobbing add life to harbors
- Cargo and passengers affect handling
- You want the feature to behave identically for every player in the server, not just the one who triggered it.

## Workflow

1. **Sample buoyancy at hull points.** Several points under the hull each apply upward force proportional to submersion depth.
   Test it with two Studio players so replication gaps show up immediately.
2. **Compute water height per point.** Flat water level plus optional sine waves evaluated at each sample position.
   Log the inputs and outputs here during development; silent failures hide in this step.
3. **Add angular damping.** Torque resistance stops endless rocking after waves or collisions.
   Keep the numbers for this in one config table so tuning does not require code edits.
4. **Model drag by direction.** Forward drag low, sideways drag high, so boats track like hulls not pucks.
   If this step yields or waits, re-check state afterwards — the world may have changed.
5. **Handle beaching gracefully.** When hull rests on terrain, buoyancy fades and friction takes over.
   Write the failure case first: what should happen when the request is invalid or late?
6. **Sync with network ownership.** Driver owns physics; server validates speed and teleport anomalies.
   Profile this under load, not in an empty baseplate, before calling it done.

## Quality checks

- Boat settles level after a wave passes.
- Turning produces slight heel into the turn.
- Loaded boat sits lower in the water.
- Beached boat can be pushed back afloat without glitching.
- A second player watching from another client sees the same result as the acting player.

## Pitfalls

- Single buoyancy point at center, causing no pitch or roll.
- Forces applied per frame without delta-time scaling.
- No angular damping, rocking forever.
- Client-only water height that disagrees between players.
- Shipping without testing at realistic ping; Studio's zero-latency local server hides timing bugs.

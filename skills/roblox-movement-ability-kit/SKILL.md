---
name: roblox-movement-ability-kit
description: Implement dash, double jump, wall-run, and slide as a coherent movement kit.
---

# Roblox Movement Ability Kit

Implement dash, double jump, wall-run, and slide as a coherent movement kit.

## When to use

Use this when traversal is a core verb: obbies, arena fighters, or parkour games.

- Dash with cooldown and direction from input or camera.
- Double jump with air control tuning.
- Wall-run and slide with stamina or cooldown costs.

## Workflow

1. Define each ability's cost, cooldown, and cancel rules in one config.
2. Read input on the client for responsiveness; send intent to the server.
3. Apply velocity changes through character physics the server can sanity-check.
4. Track ability state (charges, cooldowns) in a shared state module.
5. Add animation, sound, and FOV feedback per ability.
6. Prevent ability use during stun, death, or cutscenes.
7. Tune with metrics: dash distance, airtime, wall-run duration.
8. Playtest combined chains: dash into wall-run into double jump.

## Quality checks

- Abilities feel responsive with no rubber-banding in normal play.
- Cooldowns cannot be reset by respawning or rejoining mid-round.
- Chains work without physics explosions or clipping.
- Mobile and controller inputs can trigger every ability.

## Pitfalls

- Client-only velocity lets modified clients fly; server must bound speeds.
- Stacking velocity boosts creates unintended super-jumps.
- Wall detection raycasts need collision-group awareness.
- Too many movement options trivialize level design.

## Server authority

The server bounds speed, airtime, and ability frequency even though movement starts on the client.

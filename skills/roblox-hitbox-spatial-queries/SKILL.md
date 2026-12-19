---
name: roblox-hitbox-spatial-queries
description: Build melee and area hit detection with spatial queries instead of touched events.
---

# Roblox Hitbox Spatial Queries

Build melee and area hit detection with spatial queries instead of touched events.

## When to use

Use GetPartBoundsInBox or sphere queries when swings, explosions, and auras need reliable hit registration.

- Sword swings, punches, and ground slams.
- Explosion radius checks and heal auras.
- Trap triggers that must not miss fast-moving players.

## Workflow

1. Define hitbox size, offset, and active frames in the weapon config.
2. On the server, at the strike moment, query bounds with an OverlapParams filter.
3. Filter to character parts only; exclude the attacker's own character.
4. Deduplicate hits per character so one swing hits each target once.
5. Check line of sight with a raycast when walls should block the hit.
6. Apply damage through the central damage service with source attribution.
7. Visualize hitboxes in Studio with a debug toggle.
8. Tune active frames to the animation so hits match what players see.

## Quality checks

- A swing hits each enemy in range exactly once.
- Walls block hits when the design says they should.
- Hitbox debug view matches the animation's arc.
- Server, not client, decides who was hit.

## Pitfalls

- Touched events miss fast parts and fire unreliably for combat.
- Querying every frame for every player is expensive; query on strike frames.
- Oversized hitboxes feel unfair to victims; tune with playtests.
- Client-reported hit lists must never be trusted.

## Server authority

Clients may request an attack; the server runs the spatial query and applies results.

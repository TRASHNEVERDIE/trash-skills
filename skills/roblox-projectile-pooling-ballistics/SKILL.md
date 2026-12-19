---
name: roblox-projectile-pooling-ballistics
description: Fire fast projectiles with pooled parts, gravity drop, and server hit checks.
---

# Roblox Projectile Pooling Ballistics

Fire fast projectiles with pooled parts, gravity drop, and server hit checks.

## When to use

Use pooled projectiles for bows, cannons, spells, or slow visible bullets.

- Arrows and bolts with travel time and drop.
- Magic bolts and thrown items.
- Turret fire visible to all players.

## Workflow

1. Pre-create a pool of projectile parts on server and clients.
2. Simulate motion with velocity plus gravity each step; avoid physics constraints.
3. Raycast between last and current position to prevent tunneling.
4. On hit, resolve damage server-side and return the part to the pool.
5. Replicate spawn data (origin, direction, speed) so clients render locally.
6. Cap active projectiles per player and globally.
7. Add tracer, trail, or glow for readability at distance.
8. Despawn projectiles after max lifetime or range.

## Quality checks

- Fast projectiles never tunnel through thin walls.
- Pool reuse causes no leftover trails or sounds.
- Hit registration matches the visual impact point.
- Projectile counts stay bounded during spam tests.

## Pitfalls

- Physics-driven projectiles replicate poorly and cost more.
- Client-simulated hits must be verified against server simulation.
- Gravity drop without aim feedback frustrates players.
- Pooling without state reset leaks velocity or color.

## Server authority

Clients render projectiles; the server simulates authoritative paths and hits.

---
name: twin-stick-shooter-arena-design
description: Design twin-stick shooter arenas and enemy mixes that keep movement and aiming constantly interesting.
---

# Twin Stick Shooter Arena Design

Twin-stick fun is pressure management: enemies force movement while the player chooses targets. Arena shape and spawn logic do most of the work.

## When to use

- Arena fights feel static or players camp one corner
- Enemy types blur together in role
- Difficulty spikes when spawns overlap badly

## Workflow

1. **Shape arenas with cover and lanes**
   Pillars and walls break sightlines, create kiting loops, and give breathing room without safe corners.

2. **Assign enemy roles**
   Chasers pressure position, shooters punish standing still, tanks soak fire, splitters punish clustering.

3. **Spawn in readable waves**
   Telegraph spawn points, cap concurrent enemies, and mix roles in ratios that escalate over minutes.

4. **Reward aggressive movement**
   Pickups drop where enemies die, pulling players through danger instead of camping edges.

5. **Tune player speed versus bullet speed**
   Player slightly faster than chasers, enemy bullets dodgeable at mid-range, aim assist subtle if present.

6. **End waves with a beat**
   Brief lulls to collect drops and breathe make the next surge feel bigger.

## Quality checks

- No corner is safe for more than a few seconds
- Each enemy type changes player behavior visibly
- Deaths come from being surrounded, not off-screen spawns
- Arena loop supports continuous kiting without dead ends

## Pitfalls

- Spawning enemies directly on top of the player
- All enemies as identical chasers with more health
- Arena so large pressure never builds
- Pickups despawning before players can reach them

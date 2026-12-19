---
name: unity-navmesh-agent-tuning
description: Tune Unity NavMeshAgents so NPCs navigate crowds and doorways without jitter or stacking.
---

# Unity Navmesh Agent Tuning

NavMesh quality is mostly agent radius, avoidance settings, and update frequency. Small numbers here decide whether a crowd looks alive or broken.

## When to use

- NPCs shove each other or vibrate in doorways
- Enemies take absurd detours around simple obstacles
- Many agents cause CPU spikes on low-end devices

## Workflow

1. **Bake with honest agent size**
   Set agent radius and height to the character capsule, then rebake; an undersized radius lets agents clip walls they visually cannot pass.

2. **Separate avoidance priorities**
   Give the player escort and quest NPCs high priority (low number) and ambient crowd low priority so important agents win right-of-way.

3. **Tune stopping distance per role**
   Melee attackers stop at weapon range, ranged at firing range, followers at 2-3 m; one shared value makes everyone crowd the target.

4. **Throttle destination updates**
   Repath at 4-10 Hz per agent, staggered by instance id, instead of SetDestination every frame for the whole crowd.

5. **Handle off-mesh links deliberately**
   Add jump/drop links only where animation supports them, and set link cost so agents prefer stairs unless chasing.

6. **Recover stuck agents**
   Detect speed near zero while path pending for over a second, then nudge, repath, or warp to the nearest valid NavMesh point.

## Quality checks

- Fifty agents pass a 2 m doorway without permanent deadlock
- Agents stop at intended range and face targets without orbiting
- Pathfinding CPU stays flat as agent count doubles
- No agent stands on furniture or inside walls after a chase

## Pitfalls

- Baking the NavMesh before final level geometry, then wondering about phantom walls
- Acceleration so low agents slide past corners like ice skaters
- Angular speed too high, causing instant snapping turns
- Using NavMeshAgent movement and Rigidbody physics on the same object

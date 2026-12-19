---
name: godot-navigation-agent-pathfinding
description: Set up Godot NavigationServer, navigation meshes, and NavigationAgent avoidance for enemies and NPCs.
---

# Godot Navigation Agent Pathfinding

Set up Godot NavigationServer, navigation meshes, and NavigationAgent avoidance for enemies and NPCs.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Enemies walk into walls or get stuck on corners.
- NPCs need to path around a level with doors and obstacles.
- Crowds jitter because agents push through each other.

## Inputs to gather

- Level geometry: static vs. moving obstacles
- Agent sizes, speeds, and turning behavior
- How many agents path simultaneously

## Workflow

1. **Bake the navigation mesh.** Create NavigationRegion with agent radius/height matching your characters; rebake after level changes.
2. **Separate layers by agent size.** Small and large agents use different navigation layers and meshes.
3. **Drive movement from the agent.** Use get_next_path_position and velocity_computed for avoidance-safe movement.
4. **Enable avoidance selectively.** RVO avoidance for crowds; disable for single bosses to save CPU and avoid weird sidesteps.
5. **Handle unreachable targets.** Check is_target_reachable and fall back to patrol or idle instead of pushing walls.
6. **Use navigation links.** Links connect ledges, doors, and teleports the mesh cannot cross.
7. **Stagger path updates.** Recompute targets on timers or distance thresholds, not every physics frame for every agent.

## Quality checks

- [ ] Agents reach targets without corner-stuck oscillation.
- [ ] Crowds flow through doorways without deadlock.
- [ ] Path updates stay within CPU budget at max agent count.
- [ ] Dynamic obstacles (doors) update paths when they open/close.

## Pitfalls

- Moving agents with look_at and velocity ignoring the path.
- Navigation mesh baked with wrong agent radius, clipping corners.
- Every agent repathing every frame.
- Forgetting to rebake after moving level geometry.

**Deliverable:** A baked navmesh setup with agent tuning and unreachable-target fallbacks.

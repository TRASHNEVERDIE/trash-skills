---
name: minimap-waypoint-navigation-ux
description: Design minimaps, compasses, and waypoints that guide without replacing looking at the world.
---

# Minimap and Waypoint Navigation UX

Design minimaps, compasses, and waypoints that guide without replacing looking at the world.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Players stare at the minimap instead of the game.
- Waypoints mislead across vertical levels and interiors.
- Markers clutter until none of them matter.

## Inputs to gather

- World scale and verticality
- Objective types needing guidance
- Diegetic alternatives: signs, light, NPC directions

## Workflow

1. **Choose guidance level.** Compass, minimap, full map, or diegetic only — matched to world complexity.
2. **Handle height clearly.** Up/down arrows or floor indicators on markers in multi-level spaces.
3. **Limit active markers.** One primary objective marker; side markers toggleable and capped.
4. **Design marker language.** Shape plus color coding, readable for colorblind players.
5. **Fade guidance near target.** Marker shrinks/hides within search radius so final discovery is player's.
6. **Support custom pins.** Players place and label their own markers with notes.
7. **Test without HUD.** World should still be navigable by landmarks when HUD is off.

## Quality checks

- [ ] Players reach objectives without wrong-floor confusion.
- [ ] Screen time looking at world exceeds minimap time.
- [ ] Marker colors/shapes are distinguishable at a glance.
- [ ] Custom pins persist and can be deleted easily.

## Pitfalls

- GPS line on the ground removing all navigation gameplay.
- Quest marker pointing through a mountain with no path hint.
- Every collectible permanently marked from the start.
- Minimap rotating when players expect north-up, with no option.

**Deliverable:** A navigation UX spec covering markers, height, and guidance levels.

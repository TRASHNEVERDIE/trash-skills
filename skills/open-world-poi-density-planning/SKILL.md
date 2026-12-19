---
name: open-world-poi-density-planning
description: Plan points of interest, traversal time, and discovery rewards across an open-world map.
---

# Open World POI Density Planning

Plan points of interest, traversal time, and discovery rewards across an open-world map.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- The map is big but empty, or cluttered with identical icons.
- Travel between activities feels like downtime.
- Exploration rewards are predictable and skippable.

## Inputs to gather

- Map size and traversal speeds (foot, mount, vehicle)
- POI types: combat, puzzle, vista, resource, story
- Icon philosophy: revealed, hinted, or hidden

## Workflow

1. **Set traversal budgets.** Max seconds between meaningful decisions at each travel speed.
2. **Tier POIs by size.** Landmarks, medium sites, and small discoveries in a deliberate ratio.
3. **Vary the verb.** Rotate combat, traversal, puzzle, and observation so neighboring POIs differ.
4. **Use sightlines.** Place landmarks visible from paths; guide with silhouettes before icons.
5. **Reward curiosity.** Off-path discoveries give unique loot, lore, or shortcuts, not generic currency.
6. **Gate with soft barriers.** Strong enemies or terrain suggest order without invisible walls.
7. **Playtest blind routes.** Watch players cross the map without markers; note dead stretches.

## Quality checks

- [ ] No route crosses more than the budgeted empty time.
- [ ] Adjacent POIs offer different activities.
- [ ] Landmarks orient players without opening the map.
- [ ] Completionists and main-path players both feel served.

## Pitfalls

- Copy-pasting the same camp forty times with new names.
- Icons revealing everything, killing discovery.
- Fast travel so dense the world feels like a menu.
- POIs placed by grid instead of terrain and sightlines.

**Deliverable:** A POI map with tiers, spacing budgets, and reward table.

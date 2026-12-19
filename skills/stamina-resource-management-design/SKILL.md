---
name: stamina-resource-management-design
description: Design stamina systems for sprinting, dodging, blocking, and attacks with fair recovery and build variety.
---

# Stamina Resource Management Design

Design stamina systems for sprinting, dodging, blocking, and attacks with fair recovery and build variety.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Stamina empties and leaves players helpless and frustrated.
- Stamina is so generous it might as well not exist.
- Every action costing stamina makes combat feel sluggish.

## Inputs to gather

- Actions consuming stamina and their costs
- Recovery rate, delay, and exhaustion penalties
- Stats/gear that modify stamina

## Workflow

1. **Cost the powerful verbs.** Dodges, heavy attacks, and blocks cost; basic movement and light actions stay cheap or free.
2. **Tune recovery delay.** Short delay after spending, then fast regen; test hit-and-run rhythm.
3. **Design exhaustion fairly.** Empty stamina limits actions but never fully stuns unless clearly telegraphed.
4. **Show it clearly.** Bar flashes on insufficient stamina; audio cue for exhaustion.
5. **Scale with builds.** Stamina investment trades against damage/health in character building.
6. **Test boss pressure.** Stamina must allow dodge-attack-dodge patterns against fastest boss combos.
7. **Avoid double punishment.** Blocking costing stamina and chip health and stagger needs careful math.

## Quality checks

- [ ] Players manage stamina as a rhythm, not a wall.
- [ ] Exhaustion is readable and recoverable.
- [ ] Builds can specialize into stamina meaningfully.
- [ ] No boss combo is unavoidable due to stamina math.

## Pitfalls

- Sprinting draining the same pool needed to dodge at arrival.
- Regen so slow players stand still waiting.
- Costs hidden until the action fails.
- Enemy stamina infinite while player stamina is strict, without design reason.

**Deliverable:** A stamina cost table with recovery and exhaustion rules.

---
name: construct-behaviors-families-design
description: Use Construct behaviors and families to build reusable enemy, platform, and pickup logic with instance variables.
---

# Construct Behaviors and Families Design

Use Construct behaviors and families to build reusable enemy, platform, and pickup logic with instance variables.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Every enemy type re-implements movement and health events.
- Pickups and hazards need shared rules with different values.
- Platformer mechanics (moving, crumbling, one-way) multiply.

## Inputs to gather

- Entity categories sharing logic
- Per-type values: speed, health, score, effects
- Behavior needs: platform, bullet, sine, fade, LOS

## Workflow

1. **Group into families.** Enemies, Pickups, Hazards families carry shared instance variables and behaviors.
2. **Put shared logic on the family.** Damage, death, and scoring events reference the family once.
3. **Differentiate by variables.** Type-specific speed/health/art come from instance variables set per object type.
4. **Choose behaviors deliberately.** Platform for characters, Bullet/Sine for projectiles/patrols; avoid stacking conflicting movers.
5. **Use containers for parts.** Enemy body + health bar + shadow in a container so they spawn/destroy together.
6. **Design platform variants.** Moving, crumbling, and one-way platforms as family members with state variables.
7. **Test family picking.** Events pick family instances correctly; verify with multiple enemies on screen.

## Quality checks

- [ ] Adding an enemy type needs art plus variable values, not new events.
- [ ] Shared bug fixes apply to all family members at once.
- [ ] Containers never leave orphan health bars or shadows.
- [ ] Behavior settings are consistent across family members.

## Pitfalls

- Instance variables with same name but different meaning per object.
- Events referencing specific objects where family logic was intended.
- Too many behaviors fighting over position each tick.
- Families so broad that shared logic needs type checks everywhere.

**Deliverable:** Family definitions with shared variables, behaviors, and container rules.

---
name: controller-haptics-rumble-design
description: Design controller vibration patterns for impacts, feedback, and accessibility in your own game.
---

# Controller Haptics Rumble Design

Design controller vibration patterns for impacts, feedback, and accessibility in your own game.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Rumble is constant buzzing that players disable.
- Important events have no tactile feedback.
- Haptics differ wildly between controller types.

## Inputs to gather

- Events deserving haptics: damage, pickup, explosion, UI
- Controllers supported: Xbox, PlayStation, Switch, mobile
- Accessibility: intensity options and alternatives

## Workflow

1. **Map events to patterns.** Short tick for UI, thump for damage, rumble swell for explosions; document each.
2. **Use both motors.** Low-frequency for weight, high-frequency for texture/sharpness where supported.
3. **Scale with intensity.** Distance and damage magnitude modulate strength; cap maximum.
4. **Respect settings.** Global intensity slider including off; never required for gameplay information.
5. **Avoid fatigue.** Cooldowns so automatic weapons do not buzz continuously at full power.
6. **Test per controller.** Same pattern feels different across pads; tune profiles per device family.
7. **Pair with audio/visual.** Haptics reinforce, never replace, other feedback channels.

## Quality checks

- [ ] Players can distinguish damage, pickup, and explosion by feel.
- [ ] Rumble never masks aim or causes fatigue in long sessions.
- [ ] Intensity setting respected everywhere including menus.
- [ ] No gameplay-critical info is haptics-only.

## Pitfalls

- Full-strength rumble for every bullet fired.
- Identical pattern for success and failure.
- Forgetting mobile vibration differences.
- Haptics during cutscenes the player cannot skip or mute.

**Deliverable:** A haptics event table with patterns, intensities, and settings behavior.

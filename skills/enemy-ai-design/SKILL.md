---
name: enemy-ai-design
description: Design readable, fair enemy AI with states, perception, and behaviours that create interesting decisions.
---

# Enemy AI Design

Good enemy AI is predictable enough to outplay and varied enough to stay interesting. Design behaviour around what the player should do in response, not around simulating intelligence.

## When to use

- Creating patrol, chase, attack, and flee behaviours for enemies or NPCs.
- Fixing enemies that feel unfair, blind, psychic, or stuck on geometry.
- Designing enemy types that combine into interesting encounters.
- Tuning perception, reaction time, and difficulty scaling.

## Workflow

1. **Define the player's counterplay** — For each enemy write what the player should do: dodge, kite, interrupt, use cover, prioritise.
   - No counterplay means the enemy is a tax, not a challenge.

2. **Model states explicitly** — Idle/patrol, alert, chase, attack, stagger, retreat, dead; define transitions and timers for each.
   - Draw the state diagram before coding.

3. **Design perception fairly** — Vision cone, hearing radius, last-known-position memory, and reaction delay before attacking.
   - Telegraph detection with an icon or sound.

4. **Separate steering from decisions** — Pathfinding/steering moves the body; the state machine decides goals and attacks.
   - Stuck enemies are usually steering or navmesh problems.

5. **Telegraph attacks** — Wind-up animation, sound, and ground markers proportional to damage and area.
   - Player deaths should feel like their mistake.

6. **Vary roles, not just stats** — Rusher, ranged, tank, support, and summoner create decisions; recolouring one enemy does not.
   - Test combinations, not only solo enemies.

7. **Handle groups** — Limit simultaneous attackers with attack tokens, spread positions, and avoid perfect surround synchronisation.
   - Fair groups feel intense without being a blender.

8. **Tune with metrics** — Track time-to-kill, damage taken per encounter, and player deaths by enemy type; adjust numbers, not vibes.
   - Playtest on the intended difficulty first.

## Quality checks

- [ ] Players can explain why they died and what to do next time.
- [ ] Enemies never attack through walls or detect instantly from behind without cues.
- [ ] No enemy gets permanently stuck on geometry in test levels.
- [ ] Each enemy type forces a different player response.
- [ ] Group encounters stay fair through attacker limits.

## Pitfalls

- **Psychic AI**: Instant knowledge of player position feels like cheating; use perception and memory.
- **Stat-only difficulty**: More health and damage alone makes sponges; add behaviour changes.
- **Perfect aim**: Hitscan enemies need spread, delay, or dodgeable projectiles.
- **Navmesh neglect**: Unbaked or blocked nav areas cause stuck or teleporting enemies.
- **Same enemy, bigger**: Scaling one behaviour forever gets stale; add roles and combinations.

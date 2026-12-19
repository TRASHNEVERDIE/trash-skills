---
name: bullet-hell-pattern-design
description: Design readable bullet patterns, hitboxes, and difficulty for bullet hell shooters.
---

# Bullet Hell Pattern Design

Design readable bullet patterns, hitboxes, and difficulty for bullet hell shooters.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Patterns look impossible rather than challenging
- Deaths feel unfair
- Difficulty only adds bullet count

## Workflow
1. **Small player hitbox** — A tiny core with visible marker; graze radius rewards near misses.
   Verify this step in a playable build or simulation before moving on.
2. **Pattern primitives** — Rings, spirals, aimed fans, walls with gaps; compose bosses from named primitives.
   Verify this step in a playable build or simulation before moving on.
3. **Readability rules** — Player bullets, enemy bullets, and background use separate colors and shapes.
   Verify this step in a playable build or simulation before moving on.
4. **Telegraph patterns** — Bosses signal pattern changes with animation, sound, and a brief safe window.
   Verify this step in a playable build or simulation before moving on.
5. **Density with escape** — Every pattern leaves a reachable safe lane at player movement speed.
   Verify this step in a playable build or simulation before moving on.
6. **Difficulty by pattern, not just count** — Higher levels add aimed layers and speed, keeping gaps fair.
   Verify this step in a playable build or simulation before moving on.
7. **Bomb and resource economy** — Limited screen-clear bombs with score trade-offs for using them.
   Verify this step in a playable build or simulation before moving on.
8. **Practice modes** — Boss rush and pattern practice let players learn without full runs.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Every pattern has a reachable safe lane
- [ ] Hitbox and graze are clearly visible
- [ ] Bullet colors never confuse with background
- [ ] Practice tools exist for hard patterns

## Pitfalls
- Random bullet spam with no structure
- Hitbox as large as the ship sprite
- Patterns faster than player movement
- Background art hiding bullets

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

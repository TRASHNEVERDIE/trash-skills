---
name: roguelite-meta-progression
description: Design between-run unlocks for roguelites that reward failure without trivializing early runs.
---

# Roguelite Meta Progression

Design between-run unlocks for roguelites that reward failure without trivializing early runs.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Deaths should still move the player forward
- Permanent upgrades make the game too easy too fast
- Unlocks need to widen options, not just raise numbers

## Workflow
1. **Split horizontal and vertical progress** — New weapons, characters, and modifiers widen options; small stat gains add comfort.
   Verify this step in a playable build or simulation before moving on.
2. **Cap vertical power** — Total permanent damage/health gain stays modest so skill and run builds decide outcomes.
   Verify this step in a playable build or simulation before moving on.
3. **Currency with sinks** — One meta currency, priced so a failed run still buys something small every one or two runs.
   Verify this step in a playable build or simulation before moving on.
4. **Unlock by doing** — Tie some unlocks to achievements (beat a boss hitless, use a weapon) to teach systems.
   Verify this step in a playable build or simulation before moving on.
5. **Protect early difficulty** — The first runs must be winnable in principle; meta progress should not be a required grind wall.
   Verify this step in a playable build or simulation before moving on.
6. **Add opt-in difficulty** — Heat/ascension modifiers with cosmetic or lore rewards for players who outgrow the base game.
   Verify this step in a playable build or simulation before moving on.
7. **Show progress clearly** — A hub screen previews next unlocks and their costs so goals are always visible.
   Verify this step in a playable build or simulation before moving on.
8. **Simulate run counts** — Estimate runs to unlock everything for casual and skilled players; avoid hundred-hour tails.
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] A failed run still earns visible progress
- [ ] Skilled players can win before buying everything
- [ ] Unlocks add decisions, not only percentages
- [ ] Optional difficulty exists for mastered players

## Pitfalls
- Grind wall disguised as progression
- Permanent upgrades that erase boss mechanics
- Five meta currencies with unclear purposes
- Unlocks that are strictly worse than starting gear

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

---
name: deckbuilder-card-synergy
description: Design card pools, archetypes, and draft choices for a roguelike deckbuilder.
---

# Deckbuilder Card Synergy

Design card pools, archetypes, and draft choices for a roguelike deckbuilder.

Use this playbook when the system needs concrete rules, numbers, and
playtest criteria rather than a vague feature list.

## When to use
- Cards feel interchangeable and decks have no identity
- One archetype dominates every run
- Drafts offer choices that are never correct to take

## Workflow
1. **Define archetypes by engine, not theme** — Each build needs a resource generator, a payoff, and a way to cycle cards.
   Verify this step in a playable build or simulation before moving on.
2. **Cost curve first** — Most cards cheap, a few expensive finishers; energy gain must be scarce and exciting.
   Verify this step in a playable build or simulation before moving on.
3. **Rarity means complexity** — Commons are efficient basics, rares bend rules; rarity alone should not mean bigger numbers.
   Verify this step in a playable build or simulation before moving on.
4. **Seed draft pools** — Early picks lean toward offered archetypes so a direction emerges, while off-archetype splash cards remain.
   Verify this step in a playable build or simulation before moving on.
5. **Create cross-archetype bridges** — A few cards serve two builds, enabling pivots when drafts change.
   Verify this step in a playable build or simulation before moving on.
6. **Price removal and upgrades** — Deck thinning and card upgrades compete with new cards as meaningful shop decisions.
   Verify this step in a playable build or simulation before moving on.
7. **Test degenerate loops** — Infinite draw, infinite energy, and first-turn kills need caps or enemy answers.
   Verify this step in a playable build or simulation before moving on.
8. **Track pick and win rates per card; buff never-picked cards by role, not only by numbers.** — 
   Verify this step in a playable build or simulation before moving on.

## Quality checks
- [ ] Each archetype has generator, payoff, and cycling
- [ ] Drafts present real trade-offs, not auto-picks
- [ ] No infinite loop without deliberate setup
- [ ] Win rates spread across archetypes

## Pitfalls
- Cards that are the same effect with bigger numbers
- Archetype support too thin to ever assemble
- Energy so plentiful cost stops mattering
- Balancing by pick rate alone without context

## Deliverable

A short design note or implemented system covering the rules above,
the tuning values chosen, and the playtest evidence that the quality
checks pass. Keep values in data or config where practical so balance
can change without rewriting the system.

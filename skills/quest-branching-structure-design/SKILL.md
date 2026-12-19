---
name: quest-branching-structure-design
description: Design quests with objectives, branching choices, fail states, and rewards that respect player agency.
---

# Quest Branching Structure Design

Design quests with objectives, branching choices, fail states, and rewards that respect player agency.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- Quests feel like fetch lists with fake choices.
- Branching explodes scope and breaks later content.
- Failing a quest soft-locks progression.

## Inputs to gather

- Main vs. side quest scope and budget
- Choice consequences the game can actually track
- Reward types: story, gear, access, reputation

## Workflow

1. **State the fantasy.** Each quest promises a role or discovery, not just an errand.
2. **Map objectives as states.** Objective graph with entry, branches, merge points, and endings drawn before writing.
3. **Make choices cost something.** Branches trade resources, allies, or information; no obviously correct option.
4. **Design fail-forward.** Failure changes outcomes and rewards instead of blocking the story.
5. **Track flags minimally.** Few, named quest flags with a registry; avoid flag spaghetti.
6. **Reward the verb.** Rewards reinforce how the quest was solved (stealth tool for stealth solution).
7. **Playtest branch coverage.** Test each ending and the merge back into main content.

## Quality checks

- [ ] Every branch reaches a designed ending, none dead-ends.
- [ ] Choices are remembered by NPCs, prices, or access later.
- [ ] Quest log text matches actual objective state at all times.
- [ ] Scope per quest fits the content budget.

## Pitfalls

- Branching dialogue that reconverges with identical outcomes and no acknowledgment.
- Kill-essential-NPC paths with no fallback.
- Rewards so strong one branch becomes mandatory.
- Quest flags named flag37 with no documentation.

**Deliverable:** A quest graph with branches, fail states, flags, and rewards documented.

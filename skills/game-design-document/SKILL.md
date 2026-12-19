---
name: game-design-document
description: Write a concise game design document that a small team can actually build from.
---

# Game Design Document

A GDD is a decision tool, not a novel. It should state the fantasy, core loop, scope, and rules clearly enough that two people build the same game, and short enough that they read it.

## When to use

- Starting a game project and aligning collaborators before coding.
- Scoping a prototype, jam game, or vertical slice.
- Documenting mechanics, progression, economy, and content lists.
- Revising design after playtests without losing earlier decisions.

## Workflow

1. **State the pitch** — One paragraph: genre, platform, session length, target player, and the unique hook versus similar games.
   - If the hook needs three paragraphs, it is not clear yet.

2. **Define the core loop** — Diagram the 30-second, 5-minute, and session loops: action, reward, decision, repeat.
   - Every feature must serve one of these loops.

3. **List pillars and non-goals** — Write 3 design pillars and explicit non-goals (no multiplayer, no open world) to protect scope.
   - Non-goals prevent feature creep in meetings.

4. **Specify mechanics precisely** — For each mechanic: input, rules, numbers, feedback, failure state, and edge cases.
   - Use tables for stats, costs, and unlock levels.

5. **Plan content and progression** — List levels, enemies, items, and unlock order with rough quantities and reuse strategy.
   - Count content hours honestly against team size.

6. **Describe UX flow** — Screen list and flow: menu, HUD, pause, results, settings, plus accessibility options.
   - Sketch wireframes; words alone hide layout problems.

7. **Set milestones and cuts** — Define prototype, vertical slice, alpha, beta with dates and a cut list ordered by value.
   - Decide cuts before crunch, not during.

8. **Keep it living** — Version the document, log decisions with dates, and update after each playtest.
   - Mark unknowns as questions with an owner and deadline.

## Quality checks

- [ ] A new teammate can explain the game and build a feature from the doc alone.
- [ ] Every feature traces to a pillar or core loop; orphans are cut.
- [ ] Numbers exist for core stats, costs, and progression pacing.
- [ ] Scope fits team size and deadline with a written cut list.
- [ ] Open questions are listed, not hidden in prose.

## Pitfalls

- **Lore instead of design**: Pages of story with no mechanics cannot be built; lead with play.
- **Vague adjectives**: "Fun combat" and "epic bosses" specify nothing; add inputs, timings, and numbers.
- **Frozen document**: A GDD never updated after playtests becomes fiction; revise or delete sections.
- **Designing everything upfront**: Detail distant systems only when the core loop is proven fun.
- **No non-goals**: Without explicit exclusions, every suggestion sounds mandatory.

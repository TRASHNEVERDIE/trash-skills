---
name: game-prototyping
description: Prototype game ideas fast to test fun before investing in art, content, or full systems.
---

# Game Prototyping

A prototype answers one question: is this mechanic fun, readable, and feasible? Build the cheapest test that can fail, play it, and keep or kill the idea on evidence.

## When to use

- Testing a new mechanic, control scheme, or game concept.
- Preparing for a game jam or deciding between several ideas.
- Validating difficulty, pacing, or economy assumptions early.
- Turning a successful prototype into a production plan.

## Workflow

1. **Write the question** — State the hypothesis, e.g. players enjoy chaining dashes to cross gaps, testable in one room.
   - One prototype, one main question.

2. **Set a timebox** — Give it hours or a few days, with a hard stop and a decision point at the end.
   - Unbounded prototypes become secret full games.

3. **Greybox everything** — Primitives, flat colours, debug text, and placeholder sounds; no final art or menus.
   - If it is not fun grey, art will not save it.

4. **Build the core interaction first** — Movement, main verb, feedback, and fail state before progression or content.
   - Cut anything not needed to answer the question.

5. **Instrument lightly** — Show timers, scores, or counters on screen so tuning is visible during play.
   - Add reset and level-skip keys for fast iteration.

6. **Playtest with strangers** — Watch silently, note confusion and delight, ask what they thought the goal was.
   - Friends who know the pitch are biased testers.

7. **Decide keep, pivot, or kill** — Score against the hypothesis, list what was learned, and archive the build with notes.
   - Killing a weak idea cheaply is a success.

8. **Plan production honestly** — If keeping it, list systems to rebuild properly, content needs, and risks the prototype hid.
   - Prototype code is usually disposable; budget the rewrite.

## Quality checks

- [ ] The prototype answers its written question with observed play, not opinion.
- [ ] A stranger understands the goal within a minute without explanation.
- [ ] Build runs standalone and resets instantly for repeated tests.
- [ ] Decision and lessons are written down, even if the idea is killed.
- [ ] No final art or content was produced before fun was proven.

## Pitfalls

- **Polishing the test**: Menus and shaders delay the answer; greybox until fun is proven.
- **Testing with the designer only**: You already know the rules; watch someone who does not.
- **Feature stacking**: Adding systems mid-prototype muddies which part is fun.
- **Sunk cost**: Weeks spent do not make a dull mechanic fun; honour the timebox.
- **Keeping prototype code forever**: Hacks compound; rebuild core systems for production.

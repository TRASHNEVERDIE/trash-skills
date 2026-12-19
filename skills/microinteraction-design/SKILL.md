---
name: microinteraction-design
description: "Design small feedback animations for taps, toggles, and confirmations that clarify cause and effect."
---

# Microinteraction Design

Design small feedback animations for taps, toggles, and confirmations that clarify cause and effect.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- An interface feels dead or confusing after taps.
- State changes happen with no visible feedback.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Name the trigger, rules, feedback, and loops for each interaction.
2. Animate the property that changed: position, size, or state, not everything.
3. Keep durations near 150 to 300 milliseconds for direct manipulation.
4. Use easing that starts fast for exits and settles gently for entries.
5. Pair motion with haptics or sound only where the platform expects it.
6. Design the reduced-motion and no-animation equivalents.
7. Prototype on a real device and test rapid repeated taps.

## Quality checks

- [ ] Feedback starts within a frame or two of input.
- [ ] Motion explains where things came from.
- [ ] Repeated taps never queue up animations.
- [ ] Reduced-motion version loses no meaning.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Decorative bounce on serious actions.
- Animations slower than the task itself.
- Feedback that only color-blind users miss.
- Hover effects with no touch equivalent.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.

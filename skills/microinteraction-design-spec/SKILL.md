---
name: microinteraction-design-spec
description: Specify microinteractions (trigger, rules, feedback, loops) for buttons, toggles, likes, and other small moments.
---

# Microinteraction Design Spec

Specify microinteractions (trigger, rules, feedback, loops) for buttons, toggles, likes, and other small moments.

## When to use

- Small interactions feel broken or unresponsive
- Feedback timing and states are improvised in code
- Delight moments risk becoming annoyances

## Workflow

1. **Map the four parts** — trigger (user/system), rules (what happens), feedback (seen/heard/felt), loops/modes (repetition behavior).
2. **Design immediate feedback** — pressed state within ~100ms; optimistic UI where safe, with rollback on failure.
3. **Handle failure gracefully** — error shake, message, or revert that explains what happened and how to retry.
4. **Tune repetition** — first-time delight vs hundredth-time efficiency; animations shorten or disappear with frequency.
5. **Add sound/haptics sparingly** — only where they confirm without startling; always respect system settings.
6. **Spec the states** — default, pressed, loading, success, error with timing values engineers can implement.
7. **Test with real latency** — slow networks reveal whether feedback lies about completion.

## Quality checks

- [ ] Trigger, rules, feedback, and loops are documented
- [ ] Feedback is immediate and honest about completion
- [ ] Failure and rollback states exist
- [ ] Frequent actions stay fast
- [ ] Sound/haptics respect user settings

## Pitfalls

- **Celebration animation on every single tap:**
- **Spinner with no progress or timeout handling:**
- **Optimistic success that silently fails:**
- **Microinteractions delaying the next action:**

## Deliverable

Microinteraction specs with state diagrams, timing, and failure behavior.


## Notes

- Pilot on a small scale before rolling the method out to the whole team.
- Record assumptions explicitly and revisit them when new data arrives.
- Check the work with one fresh reviewer who was not involved in producing it.

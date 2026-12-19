---
name: reduced-motion-design
description: "Adapt animation for users who prefer reduced motion while keeping orientation and meaning intact."
---

# Reduced Motion Design

Adapt animation for users who prefer reduced motion while keeping orientation and meaning intact.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- Animations trigger discomfort for some users.
- A product must honor prefers-reduced-motion.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Audit motion: parallax, auto-play, sliding panels, animated charts.
2. Replace large movement with fades, instant cuts, or gentle opacity.
3. Keep essential motion that shows cause, but shrink distance and speed.
4. Pause auto-playing carousels and background video by default.
5. Expose a manual toggle in addition to the system setting.
6. Test that no information exists only inside an animation.
7. Document motion tiers: full, reduced, and none.

## Quality checks

- [ ] System setting is respected automatically.
- [ ] No content is lost without animation.
- [ ] Parallax and auto-play stop.
- [ ] Manual override works both ways.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Ignoring the media query entirely.
- Removing feedback along with decoration.
- Assuming reduced means no transitions at all.
- Testing only the homepage.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.

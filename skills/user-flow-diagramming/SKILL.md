---
name: user-flow-diagramming
description: Diagram user flows that cover decisions, errors, and edge cases so screens are designed as a system, not isolated pages.
---

# User Flow Diagramming

Diagram user flows that cover decisions, errors, and edge cases so screens are designed as a system, not isolated pages.

## When to use

- Before wireframing a multi-step feature
- Engineers and designers disagree on states and branches
- Flows have hidden dead-ends, loops, or permission branches

## Workflow

1. **Start from entry points** — every way users arrive (deep link, notification, search) with their differing context and auth state.
2. **Map decisions as questions** — diamonds phrased as yes/no the system or user answers; label both branches.
3. **Include unhappy paths** — validation errors, empty results, timeouts, permission denial, and abandonment/resume.
4. **Annotate system actions** — background jobs, emails, and state changes the user does not see but depends on.
5. **Check every node for exits** — no screen without a way forward, back, or out; loops have escape conditions.
6. **Mark analytics events** — instrument decision points and drop-off steps while the flow is being designed.
7. **Walk the flow with engineering** — confirm each branch is buildable and each state exists in the data model.

## Quality checks

- [ ] All entry points and auth states are covered
- [ ] Error, empty, and permission branches exist
- [ ] Every node has an exit; loops terminate
- [ ] System actions and notifications are annotated
- [ ] Analytics events are marked at decision points

## Pitfalls

- Happy-path-only diagrams that collapse in development
- Screens drawn before flow logic is agreed
- Branches labeled with vague 'else'
- Flows no one updates after launch

## Deliverable

A flow diagram with entry points, decisions, error branches, system actions, and event markers.


## Notes

- Check the work with one fresh reviewer who was not involved in producing it.
- Time-box the work and share interim findings early; late perfection helps no decision.
- Write findings in the audience's language, with jargon defined or removed.

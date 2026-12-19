---
name: user-flow-diagram-design
description: Draw user flow diagrams that show screens, decisions, and error paths clearly.
---

# User Flow Diagram Design

Draw user flow diagrams that show screens, decisions, and error paths clearly.

## When to use
- A team needs to agree on steps before building screens.
- Happy path exists but errors and exits are undefined.
- Flows must be readable by non-designers.

## Inputs to gather first
- User goal and entry points.
- Known constraints, permissions, and states.
- Tool: whiteboard, Figma, or diagram software.

## Workflow
1. Start from the user goal, not the home screen.
2. Use consistent shapes for screens, decisions, and actions.
3. Draw error, empty, and permission-denied branches.
4. Label arrows with the action or condition, not just lines.
5. Keep one flow per diagram and link sub-flows.
6. Walk the diagram with a real scenario end to end.

## Quality checks
- [ ] Every decision diamond has labeled exits.
- [ ] No screen is a dead end without a way back.
- [ ] Error paths return users to a recoverable state.
- [ ] Diagram fits one view or clearly paginated sections.

## Pitfalls
- Only drawing the happy path.
- Arrows crossing until nobody can follow.
- Mixing system architecture into a user flow.

## Deliverable
Flow diagram, branch checklist, and open-questions list.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.

---
name: error-state-ux-design
description: Design error states that explain what happened, preserve work, and offer recovery.
---

# Error State Ux Design

Design error states that explain what happened, preserve work, and offer recovery.

## When to use
- Users lose input or hit dead ends when something fails.
- Errors from network, validation, and permissions look identical.
- Support gets tickets that better errors would prevent.

## Inputs to gather first
- Known failure modes and their causes.
- What user data can be preserved.
- Support contact and status page links.

## Workflow
1. Classify errors: input, network, permission, system.
2. Say what happened in plain language first.
3. Preserve entered data wherever safe.
4. Offer the most likely recovery as the primary action.
5. Add a reference code for support when needed.
6. Test errors by forcing failures, not imagining them.

## Quality checks
- [ ] Users can retry without retyping everything.
- [ ] Message distinguishes their mistake from system failure.
- [ ] Recovery action matches the actual cause.
- [ ] Error is announced accessibly, not color alone.

## Pitfalls
- Something went wrong with no next step.
- Clearing the form on failure.
- Technical codes as the main message.

## Deliverable
Error catalog with copy, recovery actions, and test cases.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.

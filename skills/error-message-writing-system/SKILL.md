---
name: error-message-writing-system
description: Build an error message system with consistent voice, structure, and recovery guidance across a product.
---

# Error Message Writing System

Build an error message system with consistent voice, structure, and recovery guidance across a product.

## When to use

- Error messages are inconsistent, blaming, or cryptic
- Support tickets caused by unclear errors
- New features invent messages from scratch

## Workflow

1. **Define message anatomy** — what happened, why (if helpful), what to do next — in that order, every time.
2. **Classify error types** — validation, system, permission, network, empty-state-as-error; each gets tone and template.
3. **Ban blame and jargon** — no 'invalid input' or error codes alone; codes included small for support reference.
4. **Make recovery one step** — retry, edit, or contact actions inline; preserve entered data.
5. **Set voice by severity** — minor slips stay light; data loss and payment failures are serious and specific.
6. **Localize templates** — variables and pluralization handled; messages tested in longest language.
7. **Catalog and govern** — searchable message library; new messages reuse templates or justify exceptions.

## Quality checks

- [ ] Every message follows what/why/next structure
- [ ] No blame, jargon, or bare error codes
- [ ] Recovery action is inline and data preserved
- [ ] Severity-appropriate tone defined
- [ ] Message catalog is governed and reused

## Pitfalls

- **'Something went wrong' for everything:**
- **Humor during payment failure:**
- **Error codes as the whole message:**
- **Messages written by whoever shipped the feature:**

## Deliverable

An error message catalog with templates, voice rules, and examples per type.


## Notes

- Close the loop: note what changed because of this work, or why nothing did.
- Involve the people who must act on the outcome from the start, not at the readout.
- Separate observation, interpretation, and recommendation in every artifact.

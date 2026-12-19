---
name: design-token-architecture
description: "Structure color, spacing, and type tokens in primitive, semantic, and component layers for multi-theme products."
---

# Design Token Architecture

Structure color, spacing, and type tokens in primitive, semantic, and component layers for multi-theme products.

Treat this as a production playbook: gather real constraints first,
prototype at real size, and verify with the people who will use it.

## When to use

- Design and code values keep drifting apart.
- A product needs dark mode or multiple brands.
- You need a repeatable process, not a one-off guess.

## Inputs to collect first

- Audience, context of use, and the decision this design must support.
- Format, dimensions, platform or material limits, and deadline.
- Existing brand assets, content, and examples that already work.
- Budget and production constraints that rule options in or out.

## Workflow

1. Collect raw values from design files and code, then deduplicate.
2. Name primitives by value, semantics by purpose, components by usage.
3. Map semantic tokens per theme so components never hard-code color.
4. Define spacing and radius scales as tokens, not one-off numbers.
5. Publish tokens to code through one source of truth and a build step.
6. Version token changes and flag breaking renames in release notes.
7. Document each semantic token with when to use it and when not to.

## Quality checks

- [ ] Components reference semantic tokens only.
- [ ] Theme switch needs no component edits.
- [ ] Design and code token names match.
- [ ] Deprecated tokens have migration notes.
- [ ] A fresh reviewer can understand it without your explanation.

## Pitfalls

- Naming tokens after appearance like blue-500 for text.
- Three sources of truth in three tools.
- Every designer inventing spacing values.
- Renaming tokens without a migration path.

## Deliverables

- Final files in the formats production actually requires.
- Source files organized and named so another designer can continue.
- A short note recording key decisions, constraints, and open risks.
- Proof or preview shown at real size in real context.

## Handoff note

State what was tested, what was assumed, and what still needs a
real-world check after launch or print. Keep the next step obvious.

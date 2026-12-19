---
name: agent-memory-design
description: Give an agent useful memory without hoarding personal data.
---

# Agent Memory Design

Give an agent useful memory without hoarding personal data.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- An assistant forgets preferences every session
- Memory grows stale and contradictory
- Users ask what the agent remembers

## Workflow

1. Separate short-term task context from long-term preferences
2. Store facts with source and date; expire what decays
3. Let users view, edit, and delete remembered items
4. Never store secrets, passwords, or sensitive traits
5. Resolve conflicts by asking, not silently overwriting
6. Retrieve only memory relevant to the current task
7. Test memory with scenarios: changed address, changed mind

## Quality checks

- [ ] User can inspect and erase memory
- [ ] Stale facts carry dates and confidence
- [ ] Sensitive data is excluded by design
- [ ] Memory use is disclosed in responses where apt

## Pitfalls

- Remembering everything forever by default
- Inferring health or beliefs into memory
- Sharing one user's memory with another
- Letting poisoned memory steer future tasks unchecked

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

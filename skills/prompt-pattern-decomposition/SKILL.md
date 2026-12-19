---
name: prompt-pattern-decomposition
description: Break a large task into checked sub-steps an AI or agent can do reliably.
---

# Prompt Pattern: Task Decomposition

Break a large task into checked sub-steps an AI or agent can do reliably.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- One giant prompt returns shallow, error-prone work
- A report needs research, analysis, and writing
- Failures are hard to locate in a single output

## Workflow

1. Split by deliverable: outline, evidence, analysis, draft, review
2. Give each step its own inputs, output format, and done criteria
3. Pass summaries forward, not entire raw dumps, where possible
4. Checkpoint after high-risk steps for human review
5. Keep a shared facts file so steps do not contradict each other
6. Parallelise independent steps; sequence dependent ones
7. Assemble with a consistency pass for numbers, names, and dates

## Quality checks

- [ ] Each step's output is inspectable
- [ ] Contradictions between steps are checked
- [ ] Total cost/time estimated before starting
- [ ] A failed step can rerun without redoing all

## Pitfalls

- Decomposing into so many steps coordination eats the gain
- Steps silently assuming different definitions
- No checkpoint before an irreversible action
- Copying an early error through every later step

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

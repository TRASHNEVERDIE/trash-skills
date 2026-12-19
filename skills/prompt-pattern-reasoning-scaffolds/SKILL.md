---
name: prompt-pattern-reasoning-scaffolds
description: Prompt AI to plan, compare options, and check itself before answering complex questions.
---

# Prompt Pattern Reasoning Scaffolds

## When to use

- Multi-step problems
- Decisions with trade-offs
- Answers that jump to conclusions

## Workflow

1. Ask for a brief plan before the final answer.
2. Request options with pros, cons, and assumptions stated.
3. Have AI list what information is missing and how it affects the answer.
4. Ask for a check pass: verify numbers, logic, and constraints.
5. Separate exploration from the final deliverable format.
6. For maths, require step-by-step working you can audit.
7. Compare two independent attempts when stakes are high.
8. Keep final judgement yours; reasoning text can still be wrong.

## Quality checks

- Assumptions stated explicitly
- Working shown and auditable
- Missing information flagged
- Final answer follows from the analysis

## Pitfalls

- Fluent reasoning hiding a wrong step
- Endless analysis, no decision
- Treating confidence as correctness
- Skipping verification on high stakes

## Notes

- Keep a human responsible for the final result; AI drafts, you decide.
- Protect private data: share only what the task truly needs.
- Record what worked so the next run starts from evidence, not memory.
- If output conflicts with a trusted source, the source wins.
- Revisit this workflow when tools, rules, or audience change.

---
name: prompt-pattern-role-task-format
description: Structure prompts with role, task, context, constraints, and output format for reliable results.
---

# Prompt Pattern Role Task Format

## When to use

- Outputs are vague or off-target
- Reusable prompts for a team
- Complex multi-part requests

## Workflow

1. Assign a specific role with relevant expertise and limits.
2. State the task as one clear verb-led outcome.
3. Add context: audience, background, and what success looks like.
4. List constraints: length, tone, must-include, must-avoid.
5. Specify output format with an example skeleton.
6. End with a self-check instruction against the constraints.
7. Test the prompt on a small case before scaling use.
8. Save the working version with notes on when it fails.

## Quality checks

- One clear outcome per prompt
- Format example matches desired output
- Constraints testable in the result
- Prompt saved and versioned

## Pitfalls

- Role-play fluff replacing real context
- Contradictory constraints
- Format so rigid content suffers
- Never testing before team rollout

## Notes

- Keep a human responsible for the final result; AI drafts, you decide.
- Protect private data: share only what the task truly needs.
- Record what worked so the next run starts from evidence, not memory.
- If output conflicts with a trusted source, the source wins.
- Revisit this workflow when tools, rules, or audience change.

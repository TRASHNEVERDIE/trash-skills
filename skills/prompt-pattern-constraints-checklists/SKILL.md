---
name: prompt-pattern-constraints-checklists
description: Use explicit constraints and checklists in prompts to prevent common AI failure modes.
---

# Prompt Pattern Constraints Checklists

## When to use

- Outputs keep including banned content
- Length or format keeps drifting
- Compliance-sensitive writing

## Workflow

1. List must-include and must-avoid items separately.
2. Give numeric limits: words, items, reading level.
3. Add a checklist the model must verify before finishing.
4. Ask it to report any constraint it could not satisfy.
5. Order constraints by priority when they may conflict.
6. Test with an input designed to break each constraint.
7. Tighten wording where violations recur.
8. Reuse the checklist as your human review list too.

## Quality checks

- Constraints measurable, not vague
- Violations reported, not hidden
- Priority order resolves conflicts
- Checklist reused in human review

## Pitfalls

- Too many constraints causing paralysis
- Vague words like professional or good
- Assuming the model checked itself
- Constraints contradicting the task

## Notes

- Keep a human responsible for the final result; AI drafts, you decide.
- Protect private data: share only what the task truly needs.
- Record what worked so the next run starts from evidence, not memory.
- If output conflicts with a trusted source, the source wins.
- Revisit this workflow when tools, rules, or audience change.

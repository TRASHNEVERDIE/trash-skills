---
name: prompt-pattern-few-shot-examples
description: Teach AI your exact style or classification scheme with a few well-chosen examples.
---

# Prompt Pattern Few Shot Examples

## When to use

- Style is hard to describe in words
- Classifying text into your categories
- Consistent formatting across outputs

## Workflow

1. Collect three to five examples covering typical and edge cases.
2. Format examples identically: input, then output, clearly separated.
3. Keep examples short so the pattern, not content, is learned.
4. Include one tricky case showing how to handle ambiguity.
5. Ask for output in the same shape, nothing extra.
6. Test on new inputs and inspect failures for missing example types.
7. Refresh examples when your style or categories change.
8. Store the example set with the prompt as one unit.

## Quality checks

- Examples cover edge cases, not just easy ones
- Formatting identical across examples
- New outputs match the pattern
- Example set maintained over time

## Pitfalls

- Examples contradicting each other
- Too many examples burying the task
- Copying example content into outputs
- Stale examples teaching old style

## Notes

- Keep a human responsible for the final result; AI drafts, you decide.
- Protect private data: share only what the task truly needs.
- Record what worked so the next run starts from evidence, not memory.
- If output conflicts with a trusted source, the source wins.
- Revisit this workflow when tools, rules, or audience change.

---
name: ai-for-programmers-pairing
description: Use AI as a pair programmer for planning, scaffolding, and explaining code you still own.
---

# Ai For Programmers Pairing

## When to use

- Starting a feature with unclear shape
- Learning an unfamiliar library
- Stuck on a design trade-off

## Workflow

1. Describe the goal, constraints, existing stack, and what must not change.
2. Ask for a plan and file list before any code is generated.
3. Generate in small units you can read fully; reject code you cannot explain.
4. Run tests after each unit, not after a giant paste.
5. Ask AI to explain unfamiliar APIs and verify against official docs.
6. Request edge cases and failure modes for the code it just wrote.
7. Refactor generated code into your project conventions immediately.
8. Commit working increments so a bad generation is easy to revert.

## Quality checks

- You can explain every merged line
- Tests pass and cover new edge cases
- No invented library functions remain
- Secrets and keys never entered the prompt

## Pitfalls

- Pasting production credentials for context
- Accepting huge unreviewed diffs
- AI confidently using deprecated APIs
- Skipping tests because code looks right

## Notes

- Keep a human responsible for the final result; AI drafts, you decide.
- Protect private data: share only what the task truly needs.
- Record what worked so the next run starts from evidence, not memory.
- If output conflicts with a trusted source, the source wins.
- Revisit this workflow when tools, rules, or audience change.

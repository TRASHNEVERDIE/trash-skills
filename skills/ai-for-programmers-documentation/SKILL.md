---
name: ai-for-programmers-documentation
description: Use AI to draft READMEs, docstrings, and changelogs grounded in the actual codebase.
---

# Ai For Programmers Documentation

## When to use

- A project lacks a README
- API docs lag behind code
- Release notes need writing

## Workflow

1. Point AI at real code and examples; forbid inventing features or flags.
2. Draft structure first: purpose, install, quickstart, config, troubleshooting.
3. Verify every command by running it in a clean environment.
4. Generate docstrings from function behaviour, then correct intent nuances.
5. Write changelog entries from commits, grouped by user impact.
6. Add a short architecture note: main parts and how data flows.
7. Check links, version numbers, and screenshots for staleness.
8. Schedule doc review whenever public behaviour changes.

## Quality checks

- Every command tested verbatim
- No documented feature that does not exist
- Quickstart works for a fresh reader
- Versions and links are current

## Pitfalls

- AI hallucinating configuration options
- Docs describing planned, not shipped, behaviour
- Copying code comments that were already wrong
- Letting docs drift after each release

## Notes

- Keep a human responsible for the final result; AI drafts, you decide.
- Protect private data: share only what the task truly needs.
- Record what worked so the next run starts from evidence, not memory.
- If output conflicts with a trusted source, the source wins.
- Revisit this workflow when tools, rules, or audience change.

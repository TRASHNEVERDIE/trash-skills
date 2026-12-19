---
name: prompt-pattern-structured-output
description: Get machine-readable output from a model reliably, with validation.
---

# Prompt Pattern: Structured Output

Get machine-readable output from a model reliably, with validation.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Downstream code needs JSON, not prose
- Fields go missing or types flip between runs
- A form must be filled from free text

## Workflow

1. Specify the schema with field names, types, and allowed values
2. Show one filled example and one with nulls for missing data
3. Instruct: no extra commentary outside the structure
4. Validate with a parser and schema checker; retry with the error message
5. Cap retries and fall back to a human or safe default
6. Log raw outputs for debugging, scrubbing personal data
7. Test with messy inputs: typos, mixed languages, empty text

## Quality checks

- [ ] Invalid output never reaches downstream systems unchecked
- [ ] Missing data becomes null, not invented values
- [ ] Schema version is stored with prompts
- [ ] Failure rate is measured, not assumed zero

## Pitfalls

- Trusting JSON-looking text without parsing
- Letting the model invent IDs or dates to fill fields
- Huge schemas that invite partial completion
- No fallback when retries exhaust

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

---
name: agent-tool-use-design
description: Design tools an AI agent can call safely and predictably.
---

# Agent Tool-Use Design

Design tools an AI agent can call safely and predictably.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- An agent misuses APIs or invents parameters
- Tool errors confuse the agent into loops
- A workflow needs search, calculation, and file access

## Workflow

1. Give each tool one job, a clear name, and typed parameters
2. Return structured errors with a suggested next step
3. Make read tools separate from write tools; gate writes with approval
4. Add idempotency keys so retries do not double-charge or double-send
5. Log every call with inputs, outputs, and cost
6. Test with adversarial prompts that try to misuse tools
7. Cap calls, time, and spend per task

## Quality checks

- [ ] Write actions require confirmation or policy checks
- [ ] Errors are recoverable and informative
- [ ] Logs reconstruct any run
- [ ] Limits stop runaway loops

## Pitfalls

- One mega-tool that does everything vaguely
- Tools returning raw secrets to the model
- No timeout, so tasks hang forever
- Letting tool output inject new instructions unexamined

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

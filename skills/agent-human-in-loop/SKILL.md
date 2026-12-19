---
name: agent-human-in-loop
description: Place human checkpoints where agent mistakes would be costly.
---

# Agent Human-in-the-Loop Design

Place human checkpoints where agent mistakes would be costly.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- An agent drafts messages or payments autonomously
- Reviewers rubber-stamp everything
- Approval queues bottleneck the workflow

## Workflow

1. Classify actions by reversibility and blast radius
2. Auto-approve low-risk, queue medium, block high without senior review
3. Show reviewers the diff, evidence, and confidence, not just the output
4. Make rejecting easy and feedback structured
5. Sample auto-approved actions for audit
6. Measure reviewer agreement and override rates
7. Tighten or loosen gates based on measured error, not fear

## Quality checks

- [ ] High-impact actions never run unreviewed
- [ ] Reviewers see enough context to judge
- [ ] Overrides feed back into prompts or rules
- [ ] Audit sample exists for auto-approved work

## Pitfalls

- Approval fatigue from queueing trivia
- Hiding uncertainty from reviewers
- No audit trail of who approved what
- Treating a human click as liability laundering

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

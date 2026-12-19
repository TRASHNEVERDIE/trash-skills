---
name: text-classification-workflow
description: Classify messages, tickets, or reviews into categories with measured accuracy.
---

# Text Classification Workflow

Classify messages, tickets, or reviews into categories with measured accuracy.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Support tickets need routing by topic or urgency
- Reviews or feedback must be tagged at scale
- Manual tagging is inconsistent between people

## Workflow

1. Write a label guide with examples and edge cases before modelling
2. Label a representative sample; double-label a slice to measure agreement
3. Split train/test by time or author to avoid leakage
4. Start with a simple baseline (keywords or logistic regression)
5. Evaluate per class with precision/recall; rare urgent classes matter most
6. Route low-confidence items to a human queue, never force a label
7. Sample production predictions weekly for drift and new topics

## Quality checks

- [ ] Test set was never used for tuning
- [ ] Per-class metrics shown, not accuracy alone
- [ ] Human override path exists and is used
- [ ] Label guide version is stored with the model

## Pitfalls

- Training on labels that encode past bias unexamined
- Accuracy bragging on an imbalanced set
- Auto-closing tickets from a low-confidence label
- Letting the taxonomy grow without merging duplicates

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

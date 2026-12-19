---
name: ml-feature-engineering
description: Turn raw data into model features that are available at prediction time.
---

# ML Feature Engineering

Turn raw data into model features that are available at prediction time.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- A model underperforms despite a good algorithm
- Features exist in training but not in production
- Domain knowledge is not reaching the model

## Workflow

1. List what is known at prediction moment; ban everything after it
2. Build ratios, recency, and aggregates with clear windows
3. Encode categories with target encoding only inside cross-validation
4. Handle missingness as information where absence means something
5. Version feature definitions shared by training and serving code
6. Test features for leakage by checking suspiciously perfect importance
7. Keep a feature catalogue: owner, source, refresh cadence

## Quality checks

- [ ] Train/serve feature code is the same or tested equal
- [ ] No future information in any window
- [ ] Feature drift monitored after launch
- [ ] Removing a feature's effect is understood

## Pitfalls

- Leakage that inflates offline scores
- One-hot exploding high-cardinality IDs
- Hand-copied feature logic drifting between systems
- Features nobody can explain to a regulator or customer

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

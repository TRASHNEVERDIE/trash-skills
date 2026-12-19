---
name: ml-experiment-tracking
description: Record experiments so results are comparable and reproducible.
---

# ML Experiment Tracking

Record experiments so results are comparable and reproducible.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Notebooks multiply and nobody knows which run won
- A result cannot be reproduced a month later
- Compute is wasted rerunning the same idea

## Workflow

1. Log config, data version, code commit, seed, and metrics for every run
2. Name runs by hypothesis, not by date alone
3. Fix the evaluation set and metric before sweeping
4. Record failures too; they prevent repeated dead ends
5. Compare runs on identical splits before declaring a winner
6. Promote a model with its full lineage into a registry
7. Write a short conclusion per experiment: keep, kill, or follow up

## Quality checks

- [ ] Any reported number traces to a run ID
- [ ] Data and code versions are pinned
- [ ] Seeds and hardware notes exist for flaky results
- [ ] Leaderboard uses one frozen test protocol

## Pitfalls

- Tuning on the test set until it flatters
- Cherry-picking the best seed
- Losing the preprocessing that made it work
- Tracking metrics but not the decision

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

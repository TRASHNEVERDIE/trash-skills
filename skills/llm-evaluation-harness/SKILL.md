---
name: llm-evaluation-harness
description: Evaluate language-model outputs with repeatable tests instead of spot checks.
---

# LLM Evaluation Harness

Evaluate language-model outputs with repeatable tests instead of spot checks.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- A prompt or model change might help or hurt
- Demo answers look great but production varies
- Stakeholders ask how reliable the assistant is

## Workflow

1. Collect real tasks, including hard and adversarial-but-fair cases
2. Define scoring: exact checks where possible, rubrics where judgement is needed
3. Run each case multiple times; report variance, not one lucky answer
4. Include refusal and safety cases relevant to your use
5. Blind-compare versions side by side before switching
6. Track cost and latency beside quality
7. Grow the set from production failures, with user data anonymised

## Quality checks

- [ ] Eval set is versioned and frozen per comparison
- [ ] Human spot-checks validate any automated judge
- [ ] Failure examples are readable, not just scores
- [ ] Regression threshold blocks silent quality drops

## Pitfalls

- Judging by three cherry-picked demos
- Using the same model as judge without validation
- Leaking eval questions into prompts
- Reporting average quality while worst cases harm users

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

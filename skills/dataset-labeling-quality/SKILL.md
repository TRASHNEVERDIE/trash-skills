---
name: dataset-labeling-quality
description: Run a labeling effort whose labels you can defend.
---

# Dataset Labeling Quality

Run a labeling effort whose labels you can defend.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Training data needs human labels at scale
- Annotators disagree and quality is unclear
- Sensitive content may appear in the queue

## Workflow

1. Write guidelines with borderline examples before labeling starts
2. Pilot on a small batch; fix guideline ambiguity, then scale
3. Double-label a sample and measure inter-annotator agreement
4. Adjudicate disagreements into guideline updates, not blame
5. Protect annotators: warnings, breaks, opt-out for disturbing content
6. Pay fairly and on time; rushed piecework destroys quality
7. Audit a random slice of final labels against a gold set

## Quality checks

- [ ] Agreement rate reported per label
- [ ] Gold-set accuracy tracked over time
- [ ] Annotator wellbeing provisions are real
- [ ] Label provenance stored with the dataset

## Pitfalls

- Assuming majority vote equals truth on ambiguous items
- Hiding disagreement instead of learning from it
- Exposing annotators to harmful content without support
- Scraping people's data to label without rights

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

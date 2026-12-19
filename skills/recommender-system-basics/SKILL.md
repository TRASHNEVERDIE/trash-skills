---
name: recommender-system-basics
description: Build a first recommender that is useful, explainable, and not manipulative.
---

# Recommender System Basics

Build a first recommender that is useful, explainable, and not manipulative.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- A catalogue is too large to browse comfortably
- Repeat customers need relevant suggestions
- Cold-start users get generic, useless lists

## Workflow

1. Define the goal: discovery, repeat purchase, or learning — not just clicks
2. Start with strong baselines: popular, recent, similar-item
3. Use implicit signals carefully; a click is not always satisfaction
4. Evaluate offline with time-based splits, then a small live test
5. Add diversity and freshness rules so lists do not collapse to one type
6. Explain each suggestion in plain words ('because you bought X')
7. Give users controls: hide, reset history, opt out of personalisation

## Quality checks

- [ ] Offline metrics and live guardrails both tracked
- [ ] New items and new users have a deliberate path
- [ ] No sensitive traits inferred for targeting
- [ ] Popularity bias is measured across the catalogue

## Pitfalls

- Optimising clicks into outrage or addiction loops
- Recommending out-of-stock or ineligible items
- Feedback loops that bury everything except past winners
- Hiding that recommendations are paid placements

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

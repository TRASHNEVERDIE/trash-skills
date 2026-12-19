---
name: fraud-detection-signals
description: Combine signals to flag likely fraud while protecting honest customers.
---

# Fraud Detection Signals

Combine signals to flag likely fraud while protecting honest customers.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Chargebacks or fake orders are rising
- Manual review queues overflow with false alarms
- A new payment or promo channel opened abuse paths

## Workflow

1. Map the abuse you actually see; do not copy another industry's rules blindly
2. Layer weak signals: velocity, device, address mismatch, behaviour timing
3. Score and tier: allow, step-up verification, manual review, block
4. Keep a labelled set of confirmed fraud and confirmed good orders
5. Measure review precision and the cost of blocking a good customer
6. Provide an appeal path and fast unblock for mistakes
7. Share patterns internally without exposing detection thresholds publicly

## Quality checks

- [ ] False-positive cost is quantified beside fraud saved
- [ ] Reviewers see reasons, not just a score
- [ ] Rules are tested against last month's good orders
- [ ] Sensitive data use follows privacy law and minimisation

## Pitfalls

- Blocking whole regions or payment types by default
- No appeal route for wrongly blocked users
- Chasing every fraudster while checkout conversion dies
- Storing more identity data than the risk justifies

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

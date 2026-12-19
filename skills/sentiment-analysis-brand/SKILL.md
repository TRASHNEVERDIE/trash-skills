---
name: sentiment-analysis-brand
description: Track how people talk about a brand, with sarcasm and language caveats.
---

# Sentiment Analysis for Brands

Track how people talk about a brand, with sarcasm and language caveats.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Mentions are too many to read one by one
- A campaign or incident may have shifted tone
- Leadership wants a sentiment score trend

## Workflow

1. Define sources you may legally and ethically analyse; respect platform rules
2. Sample and hand-label local-language examples, including slang
3. Validate the model on your domain; generic sentiment often fails on it
4. Report volume and sentiment together; a ratio alone hides spikes
5. Separate sentiment about price, service, and product where possible
6. Read a random sample of each class weekly to catch sarcasm and bots
7. Present trends with events annotated, not as a lone score

## Quality checks

- [ ] Hand-checked accuracy on in-domain samples is known
- [ ] Bot and spam filtering is described
- [ ] Language mix (e.g. Indonesian/English) is handled explicitly
- [ ] No individual-level profiling of commenters

## Pitfalls

- Trusting an English model on mixed-language slang
- Treating sarcasm as praise
- Buying fake positive mentions to move the score
- Reporting sentiment without volume or source

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

---
name: permission-request-ux-design
description: Design permission requests (notifications, location, camera) that earn consent through timing, context, and honest value exchange.
---

# Permission Request Ux Design

Design permission requests (notifications, location, camera) that earn consent through timing, context, and honest value exchange.

## When to use

- Opt-in rates are low or users revoke permissions
- OS permission prompt is being burned on first launch
- Privacy-sensitive features need trust

## Workflow

1. **Ask in context** — request at the moment of user intent (tapping 'notify me'), never cold on first launch.
2. **Pre-prompt with value** — explain benefit and what happens next before the irreversible OS dialog; allow 'not now'.
3. **Be specific about data use** — what is collected, why, retention, and how to revoke — in plain language at the ask.
4. **Design the denied state** — graceful degraded experience and a respectful path to settings, without nagging loops.
5. **Request incrementally** — one permission at a time tied to features, not a bundle at signup.
6. **Measure quality of consent** — track grant rate plus later revocation and feature usage, not grants alone.
7. **Respect platform rules** — follow OS guidelines; never mimic system dialogs or dark-pattern the choice.

## Quality checks

- [ ] Requests occur at moment of intent
- [ ] Value and data use explained before OS prompt
- [ ] Denied state is graceful and non-nagging
- [ ] Permissions requested incrementally
- [ ] Revocation rate tracked alongside grants

## Pitfalls

- **Burning the OS prompt before showing value:**
- **Fake system dialogs tricking taps:**
- **Blocking the app until permission granted:**
- **Re-asking every session after denial:**

## Deliverable

Permission flows with pre-prompts, denied states, and consent metrics.


## Notes

- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.
- Version artifacts with dates so teams know which guidance is current.
- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.

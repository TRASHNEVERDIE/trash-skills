---
name: threat-modeling-workshop-facilitation
description: Facilitate a focused threat-modeling session that produces actionable mitigations.
---

# Threat Modeling Workshop Facilitation

Facilitate a focused threat-modeling session that produces actionable mitigations.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- A team needs to find design flaws before building the wrong thing.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Define scope, assets, and trust boundaries on a simple diagram.**
2. **Walk data flows and mark where sensitive data rests and moves.**
3. **Brainstorm threats per element using a framework such as STRIDE.**
4. **Rank threats by impact and likelihood with the whole team.**
5. **Assign mitigations with owners and dates, favoring design changes over add-ons.**
6. **Record assumptions and accepted risks explicitly.**
7. **Revisit the model when architecture or features change.**
8. **Keep the session timeboxed and the diagram readable by newcomers.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Diagram matches the real architecture.
- [ ] Top threats have owners and mitigations.
- [ ] Assumptions are written down.
- [ ] Follow-up review is scheduled.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Modeling everything and prioritizing nothing.
- Only security staff in the room.
- Listing threats with no mitigation path.
- Treating the workshop as a compliance checkbox.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

---
name: consent-management-design
description: Design consent flows that are informed, granular, and revocable.
---

# Consent Management Design

Design consent flows that are informed, granular, and revocable.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Users accept everything because choices are bundled or confusing.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Separate consent by purpose: essential, analytics, marketing, personalization.**
2. **Write plain-language explanations with examples of use.**
3. **Default optional purposes to off.**
4. **Make withdrawal as easy as giving consent, in the same settings place.**
5. **Record who consented, when, to what version of the text.**
6. **Re-ask when purposes materially change.**
7. **Honor consent across web, app, and email systems.**
8. **Test flows with real users for comprehension.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Withdrawal stops processing promptly.
- [ ] Consent records are auditable.
- [ ] Defaults respect the stricter choice.
- [ ] Comprehension testing shows users understand.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Pre-ticked boxes for marketing.
- Consent required for unrelated service features.
- Dark patterns that hide decline options.
- Storing consent in one system while others ignore it.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

---
name: anonymization-deidentification-basics
description: De-identify datasets while understanding re-identification limits.
---

# Anonymization Deidentification Basics

De-identify datasets while understanding re-identification limits.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Data must be shared for research or analytics without exposing people.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Remove direct identifiers such as names, emails, and account numbers.**
2. **Generalize quasi-identifiers like age, postcode, and dates into ranges.**
3. **Check small groups where combinations single out individuals.**
4. **Consider linkage risk from other public datasets.**
5. **Use aggregation or noise where row-level data is not needed.**
6. **Document the method and residual risk for recipients.**
7. **Contractually forbid re-identification attempts.**
8. **Re-test after adding new fields or refreshing data.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] No direct identifiers remain.
- [ ] Small-cell combinations are suppressed.
- [ ] Residual risk is documented honestly.
- [ ] Recipients agree not to re-identify.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Calling pseudonymized data anonymous.
- Leaving free-text fields full of names.
- Releasing exact timestamps and locations.
- Assuming hashing an email makes it anonymous.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

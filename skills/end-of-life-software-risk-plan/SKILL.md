---
name: end-of-life-software-risk-plan
description: Plan migration away from unsupported software before it becomes an incident.
---

# End Of Life Software Risk Plan

Plan migration away from unsupported software before it becomes an incident.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- A key application or OS no longer receives security fixes.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **List unsupported products, versions, and where they run.**
2. **Assess exposure: internet-facing, data handled, and user count.**
3. **Isolate legacy systems with segmentation and restricted access as a bridge.**
4. **Budget and schedule replacement or upgrade with owners.**
5. **Migrate data and retrain users before final cutover.**
6. **Obtain extended support only as a time-boxed bridge.**
7. **Decommission and wipe retired systems properly.**
8. **Report remaining legacy risk to leadership quarterly.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Every EOL system has an owner and exit date.
- [ ] Isolation controls are tested.
- [ ] Replacement funding is approved.
- [ ] Retired systems are removed from the network.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Running EOL browsers or Java for one old website.
- Treating extended support as a permanent answer.
- Forgetting embedded systems and printers.
- Migrating without exporting historical data.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

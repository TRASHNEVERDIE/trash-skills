---
name: patch-management-scheduling
description: Schedule OS and application patching that balances security and uptime.
---

# Patch Management Scheduling

Schedule OS and application patching that balances security and uptime.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Updates are ad hoc, skipped, or break things unexpectedly.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Inventory operating systems, browsers, and business applications with versions.**
2. **Subscribe to vendor security advisories for critical products.**
3. **Pilot patches on a small ring before broad deployment.**
4. **Set monthly windows plus an emergency path for exploited flaws.**
5. **Automate where possible and report compliance by device.**
6. **Plan reboots with users instead of surprising them.**
7. **Handle failed patches with a retry and escalation list.**
8. **Track end-of-support dates a year ahead.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Compliance percentage is known per device group.
- [ ] Emergency patch path was used or drilled.
- [ ] Pilot ring catches breakage before rollout.
- [ ] Unsupported systems have replacement plans.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Patching servers but forgetting laptops and phones.
- Delaying browser updates that fix exploited flaws.
- No rollback plan for a bad update.
- Assuming auto-update is on without checking.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

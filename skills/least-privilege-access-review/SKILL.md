---
name: least-privilege-access-review
description: Run recurring reviews that trim excessive permissions to what jobs need.
---

# Least Privilege Access Review

Run recurring reviews that trim excessive permissions to what jobs need.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Staff accumulated admin rights and shared folders over years.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Export permissions for key systems, groups, and shared drives.**
2. **Ask managers to confirm each person's access against current role.**
3. **Remove dormant accounts and stale group memberships first.**
4. **Replace standing admin rights with just-in-time elevation where possible.**
5. **Break broad groups into role-based groups with owners.**
6. **Document exceptions with expiry dates.**
7. **Automate reminders for quarterly recertification.**
8. **Track removals to prove the review has effect.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Every privileged account has a named owner.
- [ ] Exceptions expire instead of persisting.
- [ ] Dormant accounts are disabled promptly.
- [ ] Managers complete reviews on schedule.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Rubber-stamp approvals without reading lists.
- Reviewing users but not service accounts and API keys.
- Removing access without a help path for breakage.
- One annual review for fast-changing teams.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

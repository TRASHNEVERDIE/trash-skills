---
name: privileged-account-monitoring
description: Monitor admin and service accounts for misuse and dormant risk.
---

# Privileged Account Monitoring

Monitor admin and service accounts for misuse and dormant risk.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Powerful accounts exist that nobody watches day to day.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Inventory domain, cloud, database, and local admin accounts.**
2. **Vault credentials, rotate them, and require checkout for use.**
3. **Alert on privilege escalation, new admin creation, and off-hours use.**
4. **Separate daily accounts from admin accounts for IT staff.**
5. **Review service account permissions and remove interactive logon where unneeded.**
6. **Record sessions for the most sensitive systems where lawful and disclosed.**
7. **Disable default and vendor accounts or change their passwords.**
8. **Test alerts with a controlled admin action.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] All privileged accounts are inventoried and owned.
- [ ] Alerts fire in a live test.
- [ ] Service accounts cannot log in interactively without need.
- [ ] Default passwords are gone.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Shared admin passwords known by former staff.
- Alerting to an inbox nobody reads.
- Monitoring humans while ignoring automation accounts.
- Collecting session recordings without a retention policy.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

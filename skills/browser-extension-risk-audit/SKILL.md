---
name: browser-extension-risk-audit
description: Audit browser extensions for excessive permissions, abandonment, and data collection.
---

# Browser Extension Risk Audit

Audit browser extensions for excessive permissions, abandonment, and data collection.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- A browser has accumulated extensions nobody remembers installing.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Export or list every extension with its publisher and install date.**
2. **Read each permission request and flag access to all sites or clipboard.**
3. **Remove duplicates and anything unused in the last month.**
4. **Check whether each extension is still maintained and reviewed recently.**
5. **Prefer built-in browser features over third-party add-ons.**
6. **Restrict extension installation on managed work profiles.**
7. **Test key sites after removals for breakage.**
8. **Repeat the audit after any browser profile sync to a new machine.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Every remaining extension has a named purpose.
- [ ] No extension can read all sites without justification.
- [ ] Removed extensions are also removed from synced profiles.
- [ ] Work and personal profiles are separated.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Trusting star ratings instead of permissions.
- Keeping a coupon extension that reads checkout pages.
- Ignoring extensions bundled with other software.
- Auditing one browser while daily work happens in another.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

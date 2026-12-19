---
name: passkey-migration-planning
description: Plan a phased move from passwords to passkeys without locking users out of critical accounts.
---

# Passkey Migration Planning

Plan a phased move from passwords to passkeys without locking users out of critical accounts.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- An organization or household wants phishing-resistant sign-in but accounts have uneven passkey support.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Inventory accounts by criticality and current MFA method.**
2. **Check each service for passkey support and whether passwords can be disabled.**
3. **Pilot with a small group on email and identity provider first.**
4. **Require a second authenticator or recovery code before removing passwords.**
5. **Train users to recognize the passkey prompt and never approve unexpected ones.**
6. **Roll out in waves with a help-desk fallback window.**
7. **Audit remaining password-only accounts monthly and chase exceptions.**
8. **Document device-loss recovery for each platform.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Every critical account has two independent sign-in methods.
- [ ] Pilot users completed sign-in on a second device unaided.
- [ ] Recovery codes are stored offline, not in screenshots.
- [ ] Password fallback is disabled where the service allows it.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Removing passwords before testing recovery.
- Syncing passkeys to a single cloud account with weak protection.
- Assuming all browsers and older phones behave the same.
- Forgetting shared or service accounts in the inventory.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

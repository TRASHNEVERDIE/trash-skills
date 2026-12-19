---
name: business-email-compromise-defense
description: Prevent and detect mailbox takeover and payment-diversion fraud in a business.
---

# Business Email Compromise Defense

Prevent and detect mailbox takeover and payment-diversion fraud in a business.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Finance staff receive supplier bank-change requests by email.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Require callback verification to a known number for any bank-detail change.**
2. **Enforce MFA and block legacy mail protocols that bypass it.**
3. **Alert on new inbox rules, forwarding, and unusual sending patterns.**
4. **Train staff that thread hijacking uses real prior conversations.**
5. **Separate duties so one person cannot change details and approve payment.**
6. **Verify supplier changes with a second contact and a waiting period for large payments.**
7. **Keep a playbook for recalling fraudulent wires with bank contacts ready.**
8. **Audit mailbox permissions and delegate access quarterly.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Bank changes always trigger callback and dual approval.
- [ ] Legacy authentication is disabled.
- [ ] Inbox-rule alerts reach IT promptly.
- [ ] Wire-recall contacts are current.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Verifying using phone numbers inside the suspicious email.
- Relying on SPF or DMARC alone to stop look-alike domains.
- Letting one mailbox hold all payment authority.
- Deleting evidence after discovering compromise.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

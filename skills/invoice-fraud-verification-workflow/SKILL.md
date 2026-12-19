---
name: invoice-fraud-verification-workflow
description: Verify invoices and payment instructions before money leaves the business.
---

# Invoice Fraud Verification Workflow

Verify invoices and payment instructions before money leaves the business.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- Suppliers are paid by bank transfer based on emailed invoices.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Match invoice to purchase order and delivery confirmation before payment.**
2. **Check sender domain character by character against the supplier record.**
3. **Call the supplier on a stored number for first payments and bank changes.**
4. **Watch for duplicate invoice numbers and slightly altered amounts.**
5. **Set approval thresholds requiring a second person above set amounts.**
6. **Pay from a system of record, not from email attachments alone.**
7. **Train accounts payable on urgency and secrecy red flags.**
8. **Log verification steps so audits can trace decisions.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Three-way match completed before release.
- [ ] Bank changes verified out of band.
- [ ] Duplicates are flagged automatically or by checklist.
- [ ] Approvals are independent of the requester.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Paying from a forwarded invoice without source checks.
- Storing supplier bank details only in email threads.
- Rushing month-end payments past verification.
- Ignoring small test payments before large fraud.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.

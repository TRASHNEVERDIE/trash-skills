---
name: offline-conversion-import-hygiene
description: Import offline conversions from CRM or point-of-sale into ad platforms cleanly so bidding optimises toward real revenue.
---

# Offline Conversion Import Hygiene

Import offline conversions from CRM or point-of-sale into ad platforms cleanly so bidding optimises toward real revenue.
Work from real numbers and real buyer behaviour, and keep every claim
you publish provable from the product, price, or policy behind it.

## When to use

- Ad platforms optimise for form fills while revenue closes offline weeks later.
- Imported conversions duplicate, arrive late, or carry wrong values.
- Only upload data collected with proper consent and platform-compliant identifiers.

## Workflow

1. Define conversion stages worth importing: qualified lead, booked appointment, closed sale, refund.
2. Capture click identifiers and consent status at form submission and store them with the CRM record.
3. Standardise value: use actual revenue or margin consistently, in one currency, net of refunds where possible.
4. Deduplicate on transaction or lead ID so re-imports never double-count.
5. Import on a fixed schedule within the platform attribution window; late data trains bidding on stale signals.
6. Validate with a test batch: upload ten records and confirm they appear with correct values.
7. Reconcile imported totals against CRM revenue monthly and investigate gaps above a few percent.
8. Document the mapping so CRM field changes do not silently break the import.

## Quality checks

- Stages and values defined with sales and finance.
- Click IDs and consent captured at source.
- Deduplication key enforced on every import.
- Monthly reconciliation against CRM totals.

## Pitfalls

- Uploading every CRM row including unconsented contacts.
- Mixing revenue and margin values across imports.
- Importing months late, outside attribution windows.
- No test batch before full automation.

## Deliverables

- Stage and value mapping doc.
- Import schedule and dedup rules.
- Test batch verification.
- Monthly reconciliation sheet.

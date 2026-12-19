---
name: duplicate-record-deduplication
description: Deduplicate records with deterministic and fuzzy matching, survivorship rules, and an audit trail for merges.
---

# Duplicate Record Deduplication

Deduplicate records with deterministic and fuzzy matching, survivorship rules, and an audit trail for merges.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Crm or customer lists contain duplicates
- Mailings double-send
- Counts inflate from repeated signups

## Workflow
1. **Profile duplicates.** Exact matches on email, phone, ID first; measure how much is exact vs fuzzy.
   - Note the inputs and assumptions used here before moving on.
2. **Normalize match keys.** Lower-case emails, strip phone formatting and country codes, standardize names/addresses.
   - Save the evidence for this step where a reviewer can find it.
3. **Block before comparing.** Group by surname, postcode, or email domain so fuzzy comparison stays feasible.
   - If this step fails, stop and fix it rather than working around it.
4. **Score candidate pairs.** Weighted similarity on name, contact, address, birthdate; set auto-merge, review, and reject bands.
   - Compare the output against the previous step for unexplained jumps.
5. **Define survivorship.** Which record wins per field: most recent, most complete, verified source; never silently drop data.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Merge with audit trail.** Keep merged-from IDs, match score, rule applied, and a reversible mapping table.
   - Flag anything surprising here instead of smoothing it over.
7. **Prevent recurrence.** Unique constraints, signup checks, and periodic dedupe runs with reported merge counts.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Exact duplicates resolved before fuzzy work.
- [ ] Review band inspected by a human.
- [ ] Merged fields follow survivorship rules.
- [ ] Merges are reversible from audit table.

## Pitfalls
- Auto-merging on name alone.
- Deleting records without mapping table.
- Fuzzy thresholds never sampled for precision.
- Fixing list but not entry point creating dupes.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

---
name: api-pagination-cursor-design
description: Design cursor-based API pagination that stays stable under inserts and scales past offset limits.
---

# Api Pagination Cursor Design

Design cursor-based API pagination that stays stable under inserts and scales past offset limits.

## When to use

- List endpoints are slow at deep pages or skip/duplicate items.
- Designing a public list API from scratch.

## Workflow

1. Choose a stable sort key that is unique and indexed, typically (created_at, id) as a tuple.
2. Encode cursor as opaque base64 of last sort values; never expose raw SQL or offsets.
3. Fetch limit+1 rows to compute has_next without a COUNT query.
4. Validate cursor strictly and return a clear 400 for tampered or mismatched-sort cursors.
5. Document that cursors are not page numbers and total counts are approximate or omitted by design.
6. Test pagination while inserting rows mid-iteration: no duplicates, no skipped pre-existing rows.

## Example

```text
GET /orders?limit=50&cursor=eyJjIjoiMjAyNi0wMS0wMVQxMDowMDowMFoiLCJpIjoxMjN9
```

## Quality checks

- [ ] Sort key unique and indexed.
- [ ] Cursor opaque and validated.
- [ ] No COUNT on hot path unless needed.
- [ ] Insert-during-pagination test passes.

## Pitfalls

- Offset pagination on million-row tables.
- Sorting by non-unique timestamp alone.
- Cursor that clients can forge to scan other tenants.
- Changing sort order without invalidating cursors.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

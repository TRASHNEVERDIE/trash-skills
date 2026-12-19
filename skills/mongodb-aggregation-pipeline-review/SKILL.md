---
name: mongodb-aggregation-pipeline-review
description: Review MongoDB aggregation pipelines for index use, stage ordering, and memory limits.
---

# Mongodb Aggregation Pipeline Review

Review MongoDB aggregation pipelines for index use, stage ordering, and memory limits.

## When to use

- An aggregation is slow, spills, or times out.
- Building reporting queries over large collections.

## Workflow

1. Run explain with executionStats and confirm early $match uses an index instead of collection scan.
2. Move $match and $sort as early as possible; project only needed fields before $group or $lookup.
3. Check $lookup foreignField index exists; unindexed joins are the most common pipeline killer.
4. Watch memory: $group/$sort over large sets may need allowDiskUse, but treat that as a smell to reduce data first.
5. Use $facet or separate queries deliberately; avoid $unwind on huge arrays without filtering first.
6. Compare totalDocsExamined vs nReturned; a ratio far above 1 means index or stage-order work remains.

## Example

```text
db.orders.explain('executionStats').aggregate([{$match:{status:'paid'}},{$group:{_id:'$day',total:{$sum:'$amount'}}}]);
```

## Quality checks

- [ ] Early $match is index-backed.
- [ ] $lookup target indexed.
- [ ] Docs examined close to returned.
- [ ] Disk spill explained or eliminated.

## Pitfalls

- Starting pipeline with $lookup or $unwind on full collection.
- Sorting after grouping huge intermediate results.
- Regex $match without anchor preventing index use.
- allowDiskUse as first resort.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

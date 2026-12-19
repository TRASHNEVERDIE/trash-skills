---
name: mongodb-schema-migration-plan
description: Plan MongoDB schema migrations with dual-write or lazy migration and validation rules.
---

# Mongodb Schema Migration Plan

Plan MongoDB schema migrations with dual-write or lazy migration and validation rules.

## When to use

- Changing document shape in a live MongoDB collection.
- Adding required fields or splitting embedded documents.

## Workflow

1. Inventory document variants in production with $sample and schema analysis; old shapes always linger.
2. Choose strategy: lazy migrate on read/write for sparse data, batch backfill for dense, dual-write during transition for hot paths.
3. Add $jsonSchema validation in warn mode first, then strict after backfill completes.
4. Backfill in small batches by _id range with progress checkpointing and rate limiting to avoid replica lag.
5. Make application code read both old and new shapes until migration metrics show zero old documents.
6. Keep a rollback note: new fields are additive; destructive reshapes need a backup snapshot first.

## Example

```text
db.runCommand({collMod:'users',validator:{$jsonSchema:{required:['email']}},validationLevel:'moderate'});
```

## Quality checks

- [ ] Old-shape count tracked to zero.
- [ ] Backfill resumable and rate-limited.
- [ ] Validation staged warn then strict.
- [ ] App tolerates both shapes during rollout.

## Pitfalls

- Big-bang updateMany over millions of docs.
- Strict validation before backfill finishes.
- Removing old field before all readers updated.
- No snapshot before destructive change.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

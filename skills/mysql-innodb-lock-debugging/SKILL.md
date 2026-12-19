---
name: mysql-innodb-lock-debugging
description: Debug MySQL InnoDB lock waits and deadlocks using performance_schema and SHOW ENGINE INNODB STATUS.
---

# Mysql Innodb Lock Debugging

Debug MySQL InnoDB lock waits and deadlocks using performance_schema and SHOW ENGINE INNODB STATUS.

## When to use

- Transactions block, deadlock errors appear, or updates hang.
- A migration or batch job stalls other writes.

## Workflow

1. Reproduce or capture during the incident: query performance_schema.data_lock_waits for blocking and waiting threads.
2. Read the latest deadlock section of SHOW ENGINE INNODB STATUS; note tables, index, and lock modes (X, S, gap).
3. Map the SQL in both transactions and find inconsistent access order (e.g. updating rows A-then-B vs B-then-A).
4. Check for missing indexes causing gap locks over ranges, and long transactions holding locks while doing app work.
5. Fix by ordering row access consistently, shortening transactions, adding the missing index, or retrying deadlocks with backoff in code.
6. Verify under concurrent load test that deadlock rate drops; alert on Innodb_deadlocks counter.

## Example

```text
SELECT * FROM performance_schema.data_lock_waits;
```

## Quality checks

- [ ] Blocking transaction identified, not just victim.
- [ ] Access-order fix applied in code.
- [ ] Deadlock retry with jitter implemented.
- [ ] Lock wait timeout tuned deliberately.

## Pitfalls

- Killing random sessions without identifying the blocker.
- Retrying deadlocks instantly in a tight loop.
- Holding transactions open across HTTP calls.
- Lowering isolation level to hide the bug.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

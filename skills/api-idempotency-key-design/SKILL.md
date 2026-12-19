---
name: api-idempotency-key-design
description: Design idempotency keys for unsafe API operations so retries never double-charge or double-create.
---

# Api Idempotency Key Design

Design idempotency keys for unsafe API operations so retries never double-charge or double-create.

## When to use

- Clients retry POSTs and create duplicates or double payments.
- Adding safe retry support to a payments or orders API.

## Workflow

1. Require Idempotency-Key header on unsafe endpoints; scope keys per account and endpoint.
2. Store key with request hash, response status/body, and expiry (24h typical) in a unique-constrained table.
3. On replay with same key and same payload, return stored response; same key different payload returns 422.
4. Handle concurrent duplicates: insert-first with unique constraint, losers wait or return 409 with retry guidance.
5. Expire keys on schedule and document retention so clients know the safe retry window.
6. Test: double-submit, concurrent submit, retry after timeout, and key reuse with changed amount.

## Example

```text
POST /payments  Idempotency-Key: 9f2c...  -> replay returns original 201
```

## Quality checks

- [ ] Unique constraint enforces exactly-once insert.
- [ ] Payload hash mismatch rejected.
- [ ] Stored response replayed verbatim.
- [ ] Concurrent duplicate test passes.

## Pitfalls

- Idempotency only in client code.
- Key without account scoping.
- Storing key but re-executing side effects on replay.
- Infinite key retention bloating table.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

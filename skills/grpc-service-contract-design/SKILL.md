---
name: grpc-service-contract-design
description: Design gRPC protobuf contracts with backward-compatible evolution and deadline-aware clients.
---

# Grpc Service Contract Design

Design gRPC protobuf contracts with backward-compatible evolution and deadline-aware clients.

## When to use

- Internal services need typed, fast RPC contracts.
- Evolving a .proto without breaking deployed clients.

## Workflow

1. Design messages around domain entities; reserve field numbers of removed fields forever.
2. Never reuse field numbers or change types; add new optional fields for evolution.
3. Set deadlines on every client call and propagate cancellation; no deadline means hung threads.
4. Use status codes semantically (NOT_FOUND, INVALID_ARGUMENT, UNAVAILABLE) and retry only idempotent methods with backoff.
5. Version packages (v1) and run buf lint/breaking checks in CI.
6. Test with generated clients from previous version against new server before release.

## Example

```text
message GetUserRequest { string user_id = 1; }  // reserve 2;
```

## Quality checks

- [ ] Reserved numbers for removed fields.
- [ ] Deadlines on all calls.
- [ ] Breaking-change check in CI.
- [ ] Retries only on idempotent methods.

## Pitfalls

- Reusing a deleted field number.
- No deadlines, cascading hangs.
- Retrying non-idempotent writes blindly.
- Huge messages instead of streaming.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

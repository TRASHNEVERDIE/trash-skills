---
name: rest-error-response-standard
description: Standardize REST error responses with stable codes, request IDs, and safe messages.
---

# Rest Error Response Standard

Standardize REST error responses with stable codes, request IDs, and safe messages.

## When to use

- Clients cannot handle errors consistently across endpoints.
- Designing a new API's error format.

## Workflow

1. Adopt one envelope: error code (stable machine string), message (human), request_id, and optional field details.
2. Map domain errors to HTTP status deliberately: 400 validation, 401 auth, 403 permission, 404, 409 conflict, 422 semantic, 429, 5xx server.
3. Never leak stack traces, SQL, or internal hostnames; log detail server-side under the request_id.
4. Validation errors list per-field issues so forms can highlight inputs in one round trip.
5. Document every error code in API reference; codes are contract, messages may change.
6. Test error shapes in contract tests so refactors do not silently change them.

## Example

```text
{"error":{"code":"validation_failed","message":"...","request_id":"req_123","fields":{"email":"invalid"}}}
```

## Quality checks

- [ ] One envelope everywhere.
- [ ] Codes stable and documented.
- [ ] Request ID in every error.
- [ ] No internal detail leaked.

## Pitfalls

- 200 OK with error in body.
- Different shape per endpoint.
- Exposing exception messages to clients.
- Changing error codes without versioning.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

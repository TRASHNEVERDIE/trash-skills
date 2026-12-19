---
name: observability-logging-standard
description: Define structured logging standards with correlation IDs, levels, and PII rules across services.
---

# Observability Logging Standard

Define structured logging standards with correlation IDs, levels, and PII rules across services.

## When to use

- Logs are unsearchable text and incidents take hours.
- New services each log differently.

## Workflow

1. Emit JSON logs with timestamp, level, service, env, request_id/trace_id, and message.
2. Propagate correlation ID across HTTP, queues, and downstream calls; return it in error responses.
3. Set level guidance: ERROR actionable, WARN recoverable, INFO milestones, DEBUG off in prod by default.
4. Ban PII/secrets in logs: passwords, tokens, full emails/cards; hash or mask identifiers.
5. Sample high-volume debug logs; keep errors unsampled; set retention by level.
6. Build saved queries/dashboards for top incidents and link runbooks from alerts.

## Example

```text
{"level":"error","service":"api","request_id":"req_1","msg":"payment failed","code":"card_declined"}
```

## Quality checks

- [ ] Structured JSON everywhere.
- [ ] Correlation ID end-to-end.
- [ ] No secrets/PII in logs.
- [ ] Retention and sampling defined.

## Pitfalls

- console.log debugging left in production.
- Logging request bodies with passwords.
- Different formats per service.
- Alerting on every ERROR without runbook.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

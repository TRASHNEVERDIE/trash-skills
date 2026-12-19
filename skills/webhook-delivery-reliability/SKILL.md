---
name: webhook-delivery-reliability
description: Build reliable webhook delivery with signing, retries, ordering notes, and receiver debugging tools.
---

# Webhook Delivery Reliability

Build reliable webhook delivery with signing, retries, ordering notes, and receiver debugging tools.

## When to use

- Sending events to customer endpoints that may be down or slow.
- Receivers report missing or duplicate webhooks.

## Workflow

1. Sign payloads with HMAC over timestamp + body; document verification and replay window.
2. Retry with exponential backoff over hours/days, then park in dead-letter with manual replay in dashboard.
3. Treat any 2xx as success, timeout at 5-10s, and never follow redirects blindly to internal addresses (SSRF guard).
4. Include event id and type; tell receivers to dedupe by id because delivery is at-least-once.
5. Do not promise strict ordering unless sequenced per aggregate; document actual guarantee.
6. Provide delivery logs, test-event button, and endpoint disable after sustained failures with owner notification.

## Example

```text
X-Signature: t=1718000000,v1=hmac_sha256(secret, t + '.' + body)
```

## Quality checks

- [ ] HMAC signing documented.
- [ ] At-least-once + dedupe id explicit.
- [ ] Dead-letter and replay exists.
- [ ] SSRF protections on target URLs.

## Pitfalls

- Promising exactly-once delivery.
- Retrying forever at fixed interval.
- No signature, receivers cannot trust payloads.
- Blocking main request on webhook send.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

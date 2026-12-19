---
name: webhook-automation-reliability
description: Build webhook automations that verify signatures, deduplicate deliveries, queue work, and recover from failures.
---

# Webhook Automation Reliability

Build webhook automations that verify signatures, deduplicate deliveries, queue work, and recover from failures.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Payments or form webhooks occasionally double-fire or vanish
- Automations act twice
- Debugging lacks logs

## Workflow
1. **Verify signatures.** Check provider HMAC signature and timestamp tolerance before trusting payloads.
   - Note the inputs and assumptions used here before moving on.
2. **Acknowledge fast, process async.** Return 200 after enqueueing; slow handlers cause provider retries and duplicates.
   - Save the evidence for this step where a reviewer can find it.
3. **Deduplicate by event ID.** Store processed event IDs with expiry; idempotent handlers assume at-least-once delivery.
   - If this step fails, stop and fix it rather than working around it.
4. **Handle out-of-order events.** Use event timestamps/version fields; a stale update must not overwrite newer state.
   - Compare the output against the previous step for unexplained jumps.
5. **Log raw events.** Persist payload, headers, processing result for replay and dispute debugging.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Retry with dead-letter queue.** Backoff transient failures; park poison events for inspection, alert on growth.
   - Flag anything surprising here instead of smoothing it over.
7. **Test failure modes.** Replay duplicate, delayed, malformed, and unsigned events in staging.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Unsigned payloads rejected.
- [ ] Duplicate delivery causes one action.
- [ ] Out-of-order events do not regress state.
- [ ] Dead-letter queue monitored.

## Pitfalls
- Processing inline before responding.
- Assuming exactly-once delivery.
- Trusting payload without signature check.
- No raw log when provider disputes delivery.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

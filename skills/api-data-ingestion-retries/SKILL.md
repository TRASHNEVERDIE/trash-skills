---
name: api-data-ingestion-retries
description: Ingest API data reliably with pagination, rate-limit handling, idempotent upserts, and resumable checkpoints.
---

# Api Data Ingestion Retries

Ingest API data reliably with pagination, rate-limit handling, idempotent upserts, and resumable checkpoints.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A sync from a saas api drops records
- Rate limits kill nightly jobs
- Reruns create duplicates

## Workflow
1. **Read API contract.** Pagination style, rate limits, auth expiry, change timestamps, deletion semantics.
   - Note the inputs and assumptions used here before moving on.
2. **Checkpoint progress.** Persist cursor or last-modified watermark after each page; resume, not restart.
   - Save the evidence for this step where a reviewer can find it.
3. **Handle rate limits.** Respect Retry-After, exponential backoff with jitter, cap concurrency.
   - If this step fails, stop and fix it rather than working around it.
4. **Make writes idempotent.** Upsert on source primary key; rerunning a page changes nothing.
   - Compare the output against the previous step for unexplained jumps.
5. **Capture raw payloads.** Store raw JSON before transforming so parser bugs can be replayed.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Reconcile counts.** Compare source totals or counts per day with landed records; investigate gaps.
   - Flag anything surprising here instead of smoothing it over.
7. **Alert on staleness.** Monitor watermark age; silent auth expiry is the classic failure.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Rerun produces no duplicates.
- [ ] Resume works after mid-job failure.
- [ ] Rate-limit responses backed off, not hammered.
- [ ] Counts reconcile with source.

## Pitfalls
- Offset pagination while data changes underneath.
- Retrying instantly against 429s.
- Transforming without storing raw payloads.
- No alert when token expires.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

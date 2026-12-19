---
name: grpc-service-design
description: Design gRPC services with clean protobuf APIs, streaming choices, and error semantics.
---

# gRPC Service Design

Design gRPC services with clean protobuf APIs, streaming choices, and error semantics.

## When to use

- The task involves grpc service design and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Model RPCs around use cases, not tables; one method per operation clients actually perform.
2. Choose streaming only when data is genuinely incremental; unary calls are simpler to retry and observe.
3. Define error codes per failure mode and document which are safe for clients to retry.
4. Set message size limits and deadlines as part of the contract, not afterthoughts.
5. Use field masks for partial updates instead of sending whole objects with ambiguous empty fields.
6. Keep protos in a shared repo with lint and breaking-change checks in CI.
7. Generate clients for each language from the same protos to prevent drift.
8. Load test with realistic message sizes; small test payloads hide serialization costs.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Chatty APIs needing ten calls where one aggregate call would do.
- Retrying non-idempotent methods and double-applying writes.
- Streaming used for simple request-response, complicating error handling.
- Proto changes merged without breaking-change detection.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.

---
name: llm-rag-evaluation
description: Evaluate retrieval-augmented generation with golden datasets, retrieval metrics, and answer grading.
---

# LLM RAG Evaluation

Evaluate retrieval-augmented generation with golden datasets, retrieval metrics, and answer grading.

## When to use

- The task involves llm rag evaluation and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Build a golden set of real questions with reference answers and source passages.
2. Measure retrieval separately: recall at k and whether the right chunk ranks first.
3. Grade answers for faithfulness to retrieved context, not just fluency.
4. Test refusal behavior on questions the corpus cannot answer.
5. Vary chunk size, overlap, and embedding model one at a time against the same set.
6. Add adversarial cases: stale documents, near-duplicate chunks, and contradictory sources.
7. Track latency and token cost per query alongside quality scores.
8. Re-run the full evaluation on every prompt, index, or model change and diff the results.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Tuning by vibes on five hand-picked questions.
- Great answers masking broken retrieval that fails on new topics.
- Golden sets leaking into the index being evaluated.
- Ignoring cost and latency until the bill arrives.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.

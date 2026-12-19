---
name: ml-model-deployment-serving
description: Deploy ML models with versioned artifacts, shadow testing, monitoring, and rollback.
---

# ML Model Deployment Serving

Deploy ML models with versioned artifacts, shadow testing, monitoring, and rollback.

## When to use

- The task involves ml model deployment serving and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Package model, preprocessing, and dependencies as one versioned artifact.
2. Serve behind an API with input validation matching training-time feature definitions.
3. Shadow-test new models on live traffic without affecting responses, comparing outputs.
4. Monitor input drift, prediction distribution, latency, and downstream business metrics.
5. Log predictions with model version and feature snapshot for later debugging and retraining.
6. Canary releases to a small traffic slice with automatic rollback on error or drift alarms.
7. Keep the previous model warm so rollback is a config change, not a redeploy.
8. Document training data, known limitations, and intended use alongside the artifact.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Training-serving skew from preprocessing reimplemented differently online.
- Deploying without drift monitoring and discovering decay from user complaints.
- No rollback path when the new model misbehaves.
- Unversioned model files overwritten in place.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.

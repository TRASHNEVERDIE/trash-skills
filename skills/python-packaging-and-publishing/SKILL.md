---
name: python-packaging-and-publishing
description: Package a Python library with pyproject.toml, versioning, wheels, and a safe PyPI release process.
---

# Python Packaging And Publishing

Package a Python library with pyproject.toml, versioning, wheels, and a safe PyPI release process.

## When to use

- The task involves python packaging and publishing and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Use a src layout so tests import the installed package, not loose files from the working directory.
2. Declare metadata, dependencies, and optional extras in pyproject.toml; pin build backend versions for reproducibility.
3. Keep runtime dependencies minimal and move test, docs, and lint tools into optional dependency groups.
4. Version with semantic versioning and maintain a changelog entry per release describing breaking changes plainly.
5. Build sdist and wheel, then inspect both archives to confirm data files are included and junk is excluded.
6. Install the built wheel into a clean virtual environment and run a smoke import plus the test suite against it.
7. Publish to TestPyPI first, verify the project page renders, then publish the same artifacts to PyPI.
8. Tag the release in git and automate future builds from tags so artifacts always match a commit.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Importing from the repo root during tests, hiding missing package data until users install it.
- Loose dependency ranges that pull a breaking major release into user environments.
- Re-uploading a fixed file under the same version, which PyPI rejects and users cannot cache-bust.
- Shipping credentials or local config inside package data.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.

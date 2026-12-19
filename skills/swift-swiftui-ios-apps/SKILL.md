---
name: swift-swiftui-ios-apps
description: Build iOS apps with SwiftUI, structured concurrency, and a testable architecture.
---

# Swift Swiftui Ios Apps

Build iOS apps with SwiftUI, structured concurrency, and a testable architecture.

## When to use

- The task involves swift swiftui ios apps and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Model screens as state machines with enums for loading, loaded, and failed instead of scattered booleans.
2. Keep views declarative and push logic into observable view models or stores with clear ownership.
3. Use async await with task modifiers so work cancels automatically when views disappear.
4. Persist with SwiftData or files behind a repository protocol that tests can fake.
5. Design for Dynamic Type and VoiceOver from the start; check layouts at the largest text sizes.
6. Handle navigation with a typed path stack so deep links and state restoration stay manageable.
7. Profile with Instruments for hangs and memory before optimizing view code by feel.
8. Ship TestFlight builds early and test on the oldest supported device class you claim to support.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Force-unwrapping optionals in view code and crashing on edge data.
- Doing network work in view initializers that run repeatedly.
- Ignoring accessibility sizes until layouts break for real users.
- Massive views mixing layout, networking, and business rules.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.

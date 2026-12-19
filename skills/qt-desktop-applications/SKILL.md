---
name: qt-desktop-applications
description: Build cross-platform Qt desktop apps with signals and slots, models, and installer packaging.
---

# Qt Desktop Applications

Build cross-platform Qt desktop apps with signals and slots, models, and installer packaging.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- One codebase targets Windows, macOS, Linux.
- Native look and performance matter.
- Large tables need model-view separation.
- Installers and updates need planning.

## Workflow

1. **Use model-view properly.** QAbstractItemModel for data, views stay dumb.
2. **Connect with signals and slots.** Loose coupling, queued connections across threads.
3. **Keep UI thread free.** Workers on QThread, results via signals only.
4. **Internationalise from the start.** Tr() everywhere, translation files in CI.
5. **Package per platform.** Installers signed, auto-update channel decided early.
6. **Test logic headless.** Qt Test for models, GUI tests for critical flows.
7. **Profile with GammaRay or perf.** Find repaint and model bottlenecks.

## Example

```cpp
auto *model = new ItemModel(this);
view->setModel(model);
connect(refreshButton, &QPushButton::clicked,
        model, &ItemModel::reload);
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Blocking work on the UI thread.
- Widgets owning business data directly.
- Hardcoded strings blocking translation.
- Unsigned installers triggering OS warnings.
- Thread-unsafe widget access from workers.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.

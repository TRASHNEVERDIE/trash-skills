---
name: ios-uikit-legacy-apps
description: Maintain UIKit apps with view-controller discipline, Auto Layout, and gradual SwiftUI adoption.
---

# iOS UIKit Legacy Apps

Maintain UIKit apps with view-controller discipline, Auto Layout, and gradual SwiftUI adoption.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A UIKit codebase must keep shipping.
- View controllers grew into thousands of lines.
- Auto Layout conflicts spam logs.
- SwiftUI should enter screen by screen.

## Workflow

1. **Split view controllers.** Child controllers and coordinators own navigation.
2. **Extract view models.** UIKit renders, logic lives in testable types.
3. **Fix layout conflicts at the source.** Priorities and content hugging set deliberately.
4. **Reuse cells correctly.** PrepareForReuse resets every visual state.
5. **Bridge SwiftUI gradually.** UIHostingController for new screens inside UIKit flow.
6. **Audit retain cycles.** Delegates weak, closures capture lists explicit.
7. **Snapshot-test key screens.** Layout regressions caught before release.

## Example

```swift
final class ItemsViewController: UIViewController {
  private let viewModel: ItemsViewModel
  override func viewDidLoad() {
    super.viewDidLoad()
    bind(viewModel.state)
  }
}
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Massive view controllers doing networking and layout.
- Force-unwrapping outlets and optionals.
- Retain cycles through strong delegates.
- Cell reuse showing stale images.
- Rewriting everything instead of incremental adoption.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.

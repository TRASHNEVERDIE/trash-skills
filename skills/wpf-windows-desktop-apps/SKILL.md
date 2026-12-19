---
name: wpf-windows-desktop-apps
description: Build WPF apps with MVVM, data binding, commands, and responsive async UI patterns.
---

# WPF Windows Desktop Apps

Build WPF apps with MVVM, data binding, commands, and responsive async UI patterns.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A Windows line-of-business app is needed.
- Code-behind logic is untestable.
- Binding errors hide silently.
- Long operations freeze the window.

## Workflow

1. **Follow MVVM strictly.** Views bind, view models decide, models hold data.
2. **Notify changes properly.** Implement INotifyPropertyChanged via a base class or source generators.
3. **Use commands, not click handlers.** CanExecute drives button states automatically.
4. **Keep UI responsive.** Async commands with cancellation and progress reporting.
5. **Virtualise large lists.** VirtualizingStackPanel with recycling enabled.
6. **Style with resource dictionaries.** Themes swapped without touching views.
7. **Test view models headless.** No WPF types in logic under test.

## Example

```csharp
public partial class ItemsViewModel : ObservableObject {
    [ObservableProperty] private string title = "";
    [RelayCommand] private async Task SaveAsync() => await _repo.SaveAsync(Title);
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

- Business logic in code-behind.
- Binding errors ignored in output window.
- Blocking the dispatcher with .Result.
- Thousands of non-virtualised list items.
- View models referencing MessageBox directly.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.

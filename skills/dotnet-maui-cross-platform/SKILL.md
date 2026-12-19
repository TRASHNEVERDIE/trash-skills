---
name: dotnet-maui-cross-platform
description: Build .NET MAUI apps sharing C# and XAML across Android, iOS, Windows, and macOS with platform handlers.
---

# .NET MAUI Cross-Platform Apps

Build .NET MAUI apps sharing C# and XAML across Android, iOS, Windows, and macOS with platform handlers.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A C# team needs mobile plus desktop.
- Platform differences must stay isolated.
- Shell navigation structures the app.
- Native performance expectations are high.

## Workflow

1. **Share UI in XAML, split platform code.** Partial classes and handlers for differences.
2. **Navigate with Shell.** Routes registered, parameters typed and validated.
3. **Use dependency injection.** MauiProgram registers services like ASP.NET Core.
4. **Handle lifecycle events.** Sleep, resume, and permission states per platform.
5. **Test on each target early.** Layout and gestures differ more than expected.
6. **Package with store pipelines.** Signing identities managed outside the repo.
7. **Profile startup time.** AOT and trimming settings per release build.

## Example

```csharp
builder.Services.AddSingleton<IItemRepository, ItemRepository>();
builder.Services.AddTransient<ItemsViewModel>();
var app = builder.Build();
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Platform #if blocks scattered through shared code.
- Testing only on Windows desktop.
- Permissions assumed granted on mobile.
- Signing certificates committed to the repo.
- Ignoring app lifecycle state loss.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.

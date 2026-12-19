---
name: tauri-desktop-apps
description: Build lightweight Tauri desktop apps with a Rust backend, secure commands, and small bundles.
---

# Tauri Desktop Apps

Build lightweight Tauri desktop apps with a Rust backend, secure commands, and small bundles.

## When to use

- The task involves tauri desktop apps and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Define Tauri commands as the only bridge between frontend and system; validate inputs in Rust.
2. Grant capabilities through the permission system with least privilege per window.
3. Keep the frontend framework-agnostic and treat Rust as the source of truth for state and files.
4. Use the updater plugin with signed artifacts and test the update path before first release.
5. Handle file dialogs and paths through Tauri APIs so sandboxing and permissions stay correct.
6. Measure bundle size and cold start; the small footprint is the point of choosing Tauri.
7. Test on each target OS, since webview behavior differs between WebView2, WKWebView, and WebKitGTK.
8. Log from both Rust and frontend into one file users can attach to bug reports.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Granting broad filesystem permissions because narrow ones took longer to configure.
- Assuming the webview behaves identically across operating systems.
- Putting secrets in frontend code that ships inside the bundle.
- Skipping code signing and fighting OS warnings after release.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.

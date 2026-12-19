---
name: tauri-rust-commands-ipc
description: Build Tauri desktop apps with Rust commands, typed IPC, and a least-privilege capability model.
---

# Tauri Rust Commands Ipc

Tauri pairs a web frontend with a Rust core and small binaries. The capability system decides exactly what the frontend may call.

## When to use

- Desktop tools with a web UI and native performance
- File, system, or hardware access from a web frontend
- Migrating an Electron app to a smaller footprint

## Key concepts

- #[tauri::command] functions and invoke from the frontend
- Capabilities and permissions in Tauri v2 configuration
- State management with tauri::State and Mutex
- Events for Rust-to-frontend streaming

## Workflow

1. Define the command surface first: names, argument types, and error types
2. Implement Rust commands returning Result with serializable errors
3. Grant capabilities per window, least privilege by default
4. Validate all frontend input in Rust; the webview is not trusted
5. Use events for progress streams instead of polling commands
6. Keep long work off the main thread with async commands
7. Test the packaged app, not only dev mode, for permission differences

## Quality checks

- Every command validates input and returns typed errors
- Capabilities grant nothing the UI does not use
- Packaged builds behave identically to development builds
- Binary size and startup time beat the Electron baseline measurably

## Pitfalls

- Exposing shell or filesystem access broadly to the frontend
- Blocking the main thread with synchronous heavy commands
- Assuming dev-mode permissions match the packaged app
- Passing untyped JSON blobs across IPC until contracts drift

---
name: flutter-app-basics
description: Build Flutter apps with widgets, state management, navigation, and API integration.
---

# Flutter App Basics

## When to use

- Starting a cross-platform mobile app with Flutter and Dart.
- Structuring widgets, screens, and reusable components.
- Choosing state management for local and shared state.
- Fetching APIs, handling forms, and navigating between screens.
- Preparing release builds for Android and iOS.

## Workflow

1. Run `flutter doctor`, fix toolchain issues, then `flutter create app_name` and confirm it runs on an emulator or device.
2. Organise `lib/` by feature (`features/auth/`, `features/home/`) with shared widgets and services in `lib/core/` or `lib/shared/`.
3. Build UI by composing small widgets; prefer `StatelessWidget` and lift state up only where it is shared.
4. Use `setState` for simple local state; adopt Provider, Riverpod, or Bloc when state is shared across screens — pick one and stay consistent.
5. Navigate with named routes or a router package (`go_router`) for deep links and nested navigation.
6. Fetch data with the `http` package or Dio, model responses as Dart classes with `fromJson`, and handle loading/error/empty states in the UI.
7. Store secrets out of the app bundle: API keys that must stay private belong on your server, not in Dart code or assets.
8. Use `FutureBuilder`/`StreamBuilder` or your state solution's async handling; always show progress and a retry path on failure.
9. Write widget tests for key screens and unit tests for business logic; run `flutter analyze` and fix lints.
10. Build release artefacts (`flutter build appbundle`, `flutter build ios`) with proper signing, versioning, and store assets.

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

class Todo {
  final int id;
  final String title;
  Todo({required this.id, required this.title});
  factory Todo.fromJson(Map<String, dynamic> json) =>
      Todo(id: json['id'] as int, title: json['title'] as String);
}

Future<List<Todo>> fetchTodos() async {
  final res = await http.get(Uri.parse('https://api.example.com/todos'));
  if (res.statusCode != 200) {
    throw Exception('Failed to load todos: ${res.statusCode}');
  }
  final list = jsonDecode(res.body) as List;
  return list.map((e) => Todo.fromJson(e as Map<String, dynamic>)).toList();
}
```

## Quality checks

- [ ] `flutter analyze` is clean and tests pass.
- [ ] Every async screen has loading, error, and empty states.
- [ ] Layout works on small and large screens without overflow errors.
- [ ] No private API keys are embedded in the app.
- [ ] Release build is signed, versioned, and tested on a real device.
- [ ] Back navigation and deep links behave as expected.

## Pitfalls

- One giant `main.dart` with every screen and widget inside.
- Calling `setState` after `dispose`, causing lifecycle errors — check `mounted`.
- Blocking the UI thread with heavy synchronous work; use isolates for big jobs.
- Hardcoding API URLs and keys instead of environment/config files.
- Ignoring platform differences in permissions, back button, and safe areas.
- Shipping debug builds or forgetting to bump version numbers for stores.

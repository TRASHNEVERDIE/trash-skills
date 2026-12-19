---
name: android-widget-glance-home-screen
description: Build Android home-screen widgets with Jetpack Glance, responsive sizes, and efficient update strategies.
---

# Android Widget Glance Home Screen

Widgets are remote views with strict limits. Glance brings Compose-style code, but updates, sizing, and tap targets still need care.

## When to use

- Glanceable status, shortcuts, or mini-controls on the home screen
- Media, task, or calendar widgets with quick actions
- Replacing legacy RemoteViews widgets with Glance

## Key concepts

- GlanceAppWidget and GlanceAppWidgetReceiver
- SizeMode responsive layouts for different widget sizes
- WorkManager or broadcast-driven updates within quota
- Action callbacks and deep links into the app

## Workflow

1. Define the widget's one job and the data it shows at each size
2. Implement responsive layouts for small, medium, and large sizes
3. Load data in provideGlance with a repository, handling empty and error states
4. Refresh through WorkManager or app events, respecting update quotas
5. Make tap targets large and route them to the right app screen
6. Preview the widget in the picker with realistic sample content
7. Test resizing, dark mode, and launcher differences

## Quality checks

- Widget renders correctly at every supported size
- Data refreshes without draining battery or hitting update limits
- Taps open the correct screen with correct context
- Empty and signed-out states look intentional

## Pitfalls

- Updating every minute and exhausting the widget update quota
- Designing only for one launcher's grid size
- Doing network work directly in the widget without caching
- Tiny tap targets that fail accessibility guidelines

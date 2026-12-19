---
name: flutter-accessibility-semantics-audit
description: Audit Flutter screens for semantics labels, focus order, contrast, and tap targets with TalkBack and VoiceOver.
---

# Flutter Accessibility Semantics Audit

Flutter renders its own UI, so semantics are your responsibility. If it is not in the semantics tree, assistive tech cannot see it.

## When to use

- Preparing a Flutter app for accessibility review or store requirements
- Fixing unlabeled icon buttons and confusing screen-reader order
- Supporting large text, bold text, and reduced motion

## Key concepts

- Semantics widget with label, hint, button, and selected properties
- MergeSemantics and ExcludeSemantics for grouping
- debugShowSemanticsDebugger and the semantics tree in DevTools
- Minimum 48dp tap targets and contrast ratios

## Workflow

1. Turn on the semantics debugger and walk each screen's tree
2. Label every icon-only control with its action, and mark toggles with selected state
3. Merge card content into one semantics node where separate stops add noise
4. Exclude purely decorative elements from the tree
5. Test with TalkBack on Android and VoiceOver on iOS, completing one full task each
6. Scale text to 200 percent and fix overflow, clipping, and unreachable actions
7. Announce async outcomes with Semantics liveRegion or SnackBar semantics

## Quality checks

- A screen-reader user can complete the primary task end to end
- Focus order matches visual order on every screen
- All tap targets meet minimum size and spacing
- Text and essential icons pass contrast checks in light and dark themes

## Pitfalls

- Adding semantics labels that duplicate visible text and cause double announcements
- Custom-painted charts with no semantics summary
- Relying on colour alone for errors, selection, or status
- Testing only in the debugger and never with a real screen reader

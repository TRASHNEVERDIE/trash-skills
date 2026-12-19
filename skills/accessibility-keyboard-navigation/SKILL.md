---
name: accessibility-keyboard-navigation
description: Make all interactive elements keyboard operable with visible focus, logical tab order, and skip links.
---

# Accessibility Keyboard Navigation

Make all interactive elements keyboard operable with visible focus, logical tab order, and skip links.

## When to use

- Users cannot complete flows without mouse
- Focus invisible or jumps illogically
- Custom widgets (menu, tabs, carousel) trap or skip focus

## Workflow

1. Use native button/a/input where possible — free keyboard support; custom widgets follow ARIA Authoring Practices patterns (roving tabindex for menus/tabs)
2. Ensure visible :focus-visible style with sufficient contrast; never outline:none without replacement
3. Tab order follows visual/DOM order; avoid positive tabindex; fix DOM order instead
4. Add skip-to-content link as first focusable element, visible on focus
5. Support Esc to close menus/dialogs returning focus to trigger; arrow keys inside composite widgets
6. Test full flow keyboard-only: every action reachable, focus always visible, no traps

### Example: Skip link + focus

```
<a class='skip-link' href='#main'>Skip to content</a>
:focus-visible{outline:3px solid var(--focus);outline-offset:2px;}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Entire flow completable keyboard-only
- [ ] Focus indicator visible on every stop
- [ ] Esc closes overlays and restores focus

## Pitfalls

- Clickable divs without role/tabindex/key handlers
- Positive tabindex creating confusing order
- Focus outline removed for aesthetics

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.

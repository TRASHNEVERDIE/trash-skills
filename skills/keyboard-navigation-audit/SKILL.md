---
name: keyboard-navigation-audit
description: Audit keyboard navigation for logical tab order, visible focus, skip links, and trap-free interactive widgets.
---

# Keyboard Navigation Audit

Audit keyboard navigation for logical tab order, visible focus, skip links, and trap-free interactive widgets.

## When to use

- Keyboard users report getting lost or stuck
- Custom widgets (menus, grids, modals) need keyboard patterns
- WCAG operability compliance work

## Workflow

1. **Tab the whole flow** — from page load through completion; record order vs visual order mismatches.
2. **Verify focus visibility** — every stop shows a clear indicator meeting contrast; never outline:none without replacement.
3. **Test widget patterns** — menus, tabs, grids, and dialogs follow ARIA keyboard conventions (arrows, Esc, Home/End).
4. **Check focus management** — modals trap focus while open and return it on close; route changes move focus to main heading.
5. **Add skip mechanisms** — skip to content, and for long pages skip to sections; visible on focus.
6. **Hunt keyboard traps** — carousels, embedded frames, and custom controls that swallow Tab or arrows.
7. **Test shortcuts safely** — single-key shortcuts can be disabled/remapped and do not fire while typing.

## Quality checks

- [ ] Tab order matches visual/logical order
- [ ] Focus indicator visible at every stop
- [ ] Widgets follow ARIA keyboard patterns
- [ ] Modal focus trap and return verified
- [ ] No keyboard traps anywhere in flow

## Pitfalls

- **Positive tabindex hacks scrambling order:**
- **Clickable divs unreachable by keyboard:**
- **Focus disappearing after modal closes:**
- **Hover menus with no keyboard equivalent:**

## Deliverable

A keyboard audit with tab-order map, trap list, and pattern fixes.


## Notes

- Time-box the work and share interim findings early; late perfection helps no decision.
- Write findings in the audience's language, with jargon defined or removed.
- Close the loop: note what changed because of this work, or why nothing did.

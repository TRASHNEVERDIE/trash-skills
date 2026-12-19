---
name: accessibility-focus-management-modals
description: Manage focus correctly in modals/dialogs: trap, initial focus, return focus, and background inertness.
---

# Accessibility Focus Management Modals

Manage focus correctly in modals/dialogs: trap, initial focus, return focus, and background inertness.

## When to use

- Focus escapes behind modal or gets lost on close
- Screen reader reads background content while dialog open
- Dialog opens without announcement

## Workflow

1. Use native <dialog> with showModal() where possible: built-in trap, Esc, top layer; style ::backdrop
2. On open, focus first meaningful element (heading with tabindex=-1 for info dialogs, first input for form dialogs, least destructive button for confirm)
3. Make background inert (inert attribute) if not using native dialog; aria-modal=true and role=dialog/alertdialog with aria-labelledby
4. On close, return focus to invoking element; if it was removed, focus logical fallback (heading/main)
5. Trap Tab/Shift+Tab cycling within dialog for custom implementations; handle dynamically added focusables
6. Test keyboard + screen reader: dialog announced, background unreachable, Esc closes

### Example: Native dialog

```
<dialog id='dlg' aria-labelledby='dlg-title'><h2 id='dlg-title'>Confirm</h2>...</dialog>
// dlg.showModal(); on close, trigger.focus();
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Focus trapped inside while open
- [ ] Focus returns to trigger on close
- [ ] Dialog title announced on open

## Pitfalls

- Focusing close X first in destructive confirm (accidental Enter risk differs) — choose safe default
- aria-hidden on background while focus still inside it
- No return focus causing tab restart from page top

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.

---
name: modal-dialog-ux-patterns
description: Design modal dialogs with clear purpose, focus handling, and safe dismissal.
---

# Modal Dialog Ux Patterns

Design modal dialogs with clear purpose, focus handling, and safe dismissal.

## When to use
- Dialogs interrupt users or trap them without escape.
- Forms inside modals lose data on accidental close.
- Mobile dialogs overflow or hide actions.

## Inputs to gather first
- Dialog purpose: confirm, form, or information.
- Destructive versus harmless actions.
- Keyboard, screen reader, and mobile constraints.

## Workflow
1. Use modals only when interruption is justified.
2. Title states the decision, body states consequences.
3. Place primary and cancel actions consistently.
4. Trap focus inside and return it on close.
5. Confirm before discarding unsaved form input.
6. Test on small screens with keyboard open.

## Quality checks
- [ ] Escape and backdrop behavior match action risk.
- [ ] Focus order is logical and visible.
- [ ] Destructive action is never the default focus.
- [ ] Dialog fits mobile viewport with actions reachable.

## Pitfalls
- Modals for routine navigation.
- Tiny close icon as the only exit.
- Stacked modals opening more modals.

## Deliverable
Dialog patterns for confirm, form, and info with focus spec.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.

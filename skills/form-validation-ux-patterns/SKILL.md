---
name: form-validation-ux-patterns
description: Design form validation timing, messages, and recovery that help users finish instead of punishing mistakes.
---

# Form Validation Ux Patterns

Design form validation timing, messages, and recovery that help users finish instead of punishing mistakes.

## When to use

- Form abandonment and error rates are high
- Validation fires too early, too late, or cryptically
- Complex forms (checkout, application, settings)

## Workflow

1. **Validate at the right moment** — on blur for format, on submit for completeness, live only for password strength or availability checks.
2. **Reward early, punish late** — clear errors as soon as fixed; show new errors after the user leaves the field, not mid-typing.
3. **Write messages that fix** — what is wrong, why, and the exact correction with an example format where helpful.
4. **Place errors accessibly** — inline next to fields, summarized at top with anchor links, announced to screen readers, not color-alone.
5. **Preserve user input** — never clear fields on error; keep formatting forgiving (spaces in card numbers, phone formats).
6. **Prevent errors upstream** — input types, masks used carefully, defaults, and constraints communicated before entry.
7. **Measure field-level drop-off** — analytics per field reveal which validation rules cost completions.

## Quality checks

- [ ] Validation timing matches error type
- [ ] Messages state the fix, not just the fault
- [ ] Errors are inline, summarized, and announced
- [ ] Input is preserved and formats are forgiving
- [ ] Field-level analytics identify problem fields

## Pitfalls

- **Red borders with no explanation:**
- **Validating email format while still typing:**
- **Clearing the form after a server error:**
- **Strict formats rejecting valid real-world input:**

## Deliverable

A validation pattern spec: timing rules, message templates, placement, and analytics plan.


## Notes

- Record assumptions explicitly and revisit them when new data arrives.
- Check the work with one fresh reviewer who was not involved in producing it.
- Time-box the work and share interim findings early; late perfection helps no decision.

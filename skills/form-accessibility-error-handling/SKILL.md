---
name: form-accessibility-error-handling
description: Design form validation errors that are identified in text, associated with fields, summarized, and focus-managed.
---

# Form Accessibility Error Handling

Design form validation errors that are identified in text, associated with fields, summarized, and focus-managed.

## When to use

- Users cannot find which field failed or why
- Errors shown only in red border
- Submit failure loses entered data

## Workflow

1. Validate on submit (and on blur after first error); keep entered values intact on failure
2. Inline error text next to field, linked via aria-describedby, field aria-invalid=true; error text states fix ('Enter email like name@example.com')
3. Error summary at top with links to each field (anchor + focus), role=alert or focus moved to summary on submit
4. Mark required fields in text/aria-required, not color/asterisk alone without legend
5. Use appropriate input types/autocomplete attributes to reduce errors (email, tel, autocomplete=name/street-address)
6. Test screen reader: submitting invalid form announces summary, links move focus to fields, correction clears error

### Example: Field error

```
<label for='email'>Email</label>
<input id='email' type='email' autocomplete='email' aria-invalid='true' aria-describedby='email-err'>
<p id='email-err'>Enter an email like name@example.com</p>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Every error identified in text and linked to field
- [ ] Summary links focus correct fields
- [ ] Data preserved after failed submit

## Pitfalls

- Placeholder as only label disappearing on input
- Clearing form on error forcing re-entry
- Vague 'invalid input' messages

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.

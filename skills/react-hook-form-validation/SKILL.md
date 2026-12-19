---
name: react-hook-form-validation
description: Build performant accessible forms with React Hook Form, schema validation, and server error mapping.
---

# React Hook Form Validation

Build performant accessible forms with React Hook Form, schema validation, and server error mapping.

## When to use

- Large form re-renders on every keystroke with controlled state
- Validation logic is duplicated between client and server
- Server returns field errors that must appear inline

## Workflow

1. Register fields with `useForm({ resolver: zodResolver(schema), mode:'onBlur' })` sharing schema shape with API contract
2. Use uncontrolled inputs via register; use Controller only for custom components (select, date picker)
3. Display errors with aria-invalid and aria-describedby pointing to error id; move focus to first error on submit
4. Map server 422 field errors via `setError(field,{message})`; show non-field errors in a summary region
5. Handle async submit: disable button, preserve values on failure, reset only on success
6. Test keyboard-only completion and screen reader error announcement

### Example: Schema form

```
const {register,handleSubmit,formState:{errors}}=useForm({resolver:zodResolver(schema)});
<input {...register('email')} aria-invalid={!!errors.email} aria-describedby='email-err'/>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Typing does not re-render whole form
- [ ] Client and server validation messages agree
- [ ] First invalid field receives focus after failed submit

## Pitfalls

- Validating on every keystroke (mode:onChange) causing error flicker
- Forgetting to unregister conditional fields leaving stale values
- Showing errors only by color with no text/aria

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.

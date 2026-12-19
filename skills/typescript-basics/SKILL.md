---
name: typescript-basics
description: Add practical TypeScript types to JavaScript projects without over-engineering the type system.
---

# TypeScript Basics

## When to use

- Converting a JavaScript file or project to TypeScript.
- Typing function inputs, API responses, and component props.
- Choosing between `interface`, `type`, unions, and generics.
- Fixing `any` leaks and strict-mode errors incrementally.
- Setting up `tsconfig` for a new project.

## Workflow

1. Start with a sensible `tsconfig`: `strict: true`, `moduleResolution: bundler` (or `node16` for Node), `target` matching your runtime.
2. Type the boundaries first: function parameters and returns, API payloads, component props. Let inference handle local variables.
3. Model data with `interface` for object shapes you extend, `type` for unions, tuples, and mapped or utility types.
4. Prefer discriminated unions (`{ status: "ok", data } | { status: "error", message }`) over optional-everything objects.
5. Replace `any` with `unknown` at trust boundaries and narrow with type guards before use.
6. Use generics only when a function truly works over many types, e.g. `first<T>(items: T[]): T | undefined`.
7. Derive types with utility types (`Pick`, `Omit`, `Partial`, `Record`) instead of duplicating field lists.
8. Validate external data at runtime (for example with Zod) — types are erased at runtime and APIs can change without notice.
9. Migrate incrementally: rename one file at a time, keep `allowJs` during transition, and ban new `any` with a lint rule.
10. Run `tsc --noEmit` in CI so type errors fail the build even if the bundler transpiles happily.

```ts
type Result<T> =
  | { status: "ok"; data: T }
  | { status: "error"; message: string };

interface User {
  id: string;
  name: string;
  email: string;
}

async function fetchUser(id: string): Promise<Result<User>> {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) return { status: "error", message: `HTTP ${res.status}` };
  const data: unknown = await res.json();
  if (!isUser(data)) return { status: "error", message: "Bad payload" };
  return { status: "ok", data };
}

function isUser(value: unknown): value is User {
  return (
    typeof value === "object" && value !== null &&
    "id" in value && "email" in value
  );
}
```

## Quality checks

- [ ] `tsc --noEmit` passes with `strict` enabled.
- [ ] No unexplained `any`; unavoidable ones carry a comment and a TODO.
- [ ] External payloads are validated at runtime, not just cast.
- [ ] Public functions and props have explicit, readable types.
- [ ] String unions are preferred over enums unless interop requires enums.
- [ ] Editor autocomplete works — a sign types actually flow through the code.

## Pitfalls

- Casting with `as User` instead of validating, hiding real API changes.
- Typing every obvious local variable, creating noise and churn.
- Overly clever generics that nobody on the team can read or debug.
- Using `// @ts-ignore` without explanation; prefer `@ts-expect-error` with a reason.
- Optional fields everywhere instead of discriminated unions for states.
- Forgetting types are erased — runtime checks are still required.

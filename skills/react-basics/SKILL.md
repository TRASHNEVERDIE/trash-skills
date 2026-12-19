---
name: react-basics
description: Build maintainable React interfaces with components, props, state, effects, and forms.
---

# React Basics

## When to use

- Starting a new React app or adding a feature to an existing one.
- Splitting a page into reusable components with clear props.
- Managing local state, derived values, lists, and conditional rendering.
- Fetching data in the browser with loading and error states.
- Debugging re-renders, stale closures, or broken form behaviour.

## Workflow

1. Scaffold with Vite (`npm create vite@latest app -- --template react`) or use the project's existing setup; check `package.json` scripts before adding tooling.
2. Sketch the component tree first: page, layout, and leaf components. Keep data ownership at the lowest common parent that needs it.
3. Define props explicitly and keep components pure: same props in, same UI out. Pass callbacks down for events instead of mutating props.
4. Use `useState` for values that change the UI. Compute cheap derived values inline; reserve `useMemo` for measurably expensive work.
5. Use `useEffect` only to synchronise with external systems (fetch, subscriptions, timers), and always return a cleanup function.
6. Render lists with stable keys from the data id, never the array index when items can reorder, insert, or delete.
7. Build forms as controlled inputs where validation matters; validate on submit, show field-level errors, and disable submit while pending.
8. Extract repeated logic into a custom hook (`useTodos`, `useDebouncedValue`) once two components need it, not before.
9. Handle every async state explicitly: loading skeleton, empty state, error with retry, and success. Never leave a blank screen.
10. Test behaviour with React Testing Library: render, query by role or label, simulate user events, assert what the user sees.

```jsx
import { useEffect, useState } from "react";

export function TodoList() {
  const [items, setItems] = useState([]);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();
    fetch("/api/todos", { signal: controller.signal })
      .then((r) => (r.ok ? r.json() : Promise.reject(new Error(r.status))))
      .then(setItems)
      .catch((e) => e.name !== "AbortError" && setError(e.message));
    return () => controller.abort();
  }, []);

  if (error) return <p role="alert">Failed to load: {error}</p>;
  return (
    <ul>
      {items.map((t) => (
        <li key={t.id}>{t.title}</li>
      ))}
    </ul>
  );
}
```

## Quality checks

- [ ] No console warnings about keys, controlled inputs, or setState during render.
- [ ] Loading, empty, error, and success states are all reachable and readable.
- [ ] Keyboard users can tab through interactive elements with visible focus.
- [ ] Components receive data via props; none reaches into another's state.
- [ ] Lint and tests pass; production build succeeds with no unused imports.
- [ ] Images have alt text and icon buttons have accessible names.

## Pitfalls

- Storing derived data in state, then forgetting to keep it in sync — compute it instead.
- Using array index as key, causing wrong row state after deletions or sorting.
- Fetching in `useEffect` without aborting, so a slow old response overwrites a newer one.
- Mutating state objects or arrays in place; always create a new reference.
- Prop-drilling through many layers when context or composition would be clearer.
- Adding `useMemo`/`useCallback` everywhere without measuring — complexity, not speed.

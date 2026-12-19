---
name: tailwind-css-workflow
description: Style interfaces consistently with Tailwind utilities, design tokens, and responsive patterns.
---

# Tailwind CSS Workflow

## When to use

- Setting up Tailwind in a new or existing project.
- Building responsive layouts without writing custom CSS files.
- Extracting repeated utility patterns into components or tokens.
- Adding dark mode, custom colours, fonts, or spacing scales.
- Fixing class conflicts, missing styles, or bloated markup.

## Workflow

1. Install Tailwind per your framework guide, then confirm the content globs cover every template file so classes are not purged.
2. Define design tokens first — brand colours, font family, spacing — in the theme config instead of scattering arbitrary values like `w-[137px]`.
3. Lay out mobile-first: base classes for small screens, then `sm:` / `md:` / `lg:` overrides. Test at 360px before desktop.
4. Compose with flex and grid utilities (`flex items-center gap-4`, `grid md:grid-cols-3`) rather than margins on every child.
5. Extract a component, not `@apply` everywhere, when a button or card pattern repeats three or more times; expose variants as props.
6. Use state variants deliberately: `hover:`, `focus-visible:`, `disabled:`, `aria-expanded:`, plus group/peer for parent-driven states.
7. Add dark mode with the `dark:` variant and a class strategy if users toggle it; check contrast in both modes.
8. Keep class order consistent (layout, spacing, typography, colour, state); the Prettier Tailwind plugin sorts automatically.
9. Audit arbitrary values regularly: repeated ones become tokens, one-offs stay inline with a clear reason.
10. Verify production CSS: class names built by string concatenation are invisible to the compiler and will be missing.

```html
<article class="rounded-2xl bg-white p-5 shadow-sm ring-1 ring-slate-200
                dark:bg-slate-900 dark:ring-slate-800">
  <h3 class="text-lg font-semibold text-slate-900 dark:text-white">
    Starter plan
  </h3>
  <p class="mt-1 text-sm text-slate-600 dark:text-slate-300">
    Everything a small team needs to launch.
  </p>
  <button class="mt-4 rounded-lg bg-brand-600 px-4 py-2 text-sm font-medium
                 text-white hover:bg-brand-500 focus-visible:outline-none
                 focus-visible:ring-2 focus-visible:ring-brand-600
                 disabled:opacity-50">
    Choose plan
  </button>
</article>
```

## Quality checks

- [ ] Layout holds at 360px, 768px, and 1280px with no horizontal scroll.
- [ ] Text contrast passes WCAG AA in light and dark modes.
- [ ] Interactive elements have visible `focus-visible` styles.
- [ ] No dynamically concatenated class names that purging would remove.
- [ ] Repeated patterns are components; tokens replace repeated arbitrary values.
- [ ] Production CSS is lean and every used class is present.

## Pitfalls

- Building class names dynamically (`bg-${color}-500`) so the compiler never sees them.
- Overusing `@apply` to recreate a CSS framework inside Tailwind.
- Desktop-first classes with `max-md:` patches everywhere instead of mobile-first.
- Arbitrary values for everything, defeating the spacing and colour system.
- Forgetting content globs for new folders, so styles silently disappear.
- Removing focus outlines for looks and breaking keyboard navigation.

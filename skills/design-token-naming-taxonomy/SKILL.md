---
name: design-token-naming-taxonomy
description: Design a token naming taxonomy (primitive, semantic, component) that scales across themes, platforms, and teams.
---

# Design Token Naming Taxonomy

Design a token naming taxonomy (primitive, semantic, component) that scales across themes, platforms, and teams.

## When to use

- Introducing design tokens or migrating from raw values
- Token names confuse designers or collide across platforms
- Theming, dark mode, or white-labeling is on the roadmap

## Workflow

1. **Layer the tokens** — primitive (raw values), semantic (purpose), component (scoped) — components reference semantic, never primitives directly.
2. **Name by purpose, not appearance** — color.text.primary survives rebranding; color.blue.500 as a text token does not.
3. **Define the naming grammar** — category.property.role.state pattern documented with examples and a decision tree for new tokens.
4. **Scope state and variant** — hover, disabled, inverse, and on-color variants named consistently across component families.
5. **Map platform outputs** — one source generating CSS variables, iOS, Android, and Figma variables with platform-legal casing.
6. **Govern additions** — new token requests justify why existing semantic tokens fail; deprecations alias before removal.
7. **Audit usage** — find raw values and primitive misuse in code and design files; track token coverage per component.

## Quality checks

- [ ] No component token references a primitive directly
- [ ] Names describe purpose and survive a rebrand test
- [ ] Grammar covers state, role, and variant consistently
- [ ] All platforms generate from one source of truth
- [ ] Deprecation path exists before tokens are removed

## Pitfalls

- **Naming by color appearance:** breaks under dark mode
- **Token explosion:** a token per component per state with no reuse
- **Design and code names drifting apart:**
- **Renaming tokens without aliases, breaking consumers:**

## Deliverable

A token taxonomy doc with layers, naming grammar, examples, and governance process.


## Notes

- Involve the people who must act on the outcome from the start, not at the readout.
- Separate observation, interpretation, and recommendation in every artifact.
- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.

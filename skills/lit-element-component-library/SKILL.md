---
name: lit-element-component-library
description: Build a Lit-based web component library with reactive properties, templates, and distribution for multiple frameworks.
---

# Lit Element Component Library

Build a Lit-based web component library with reactive properties, templates, and distribution for multiple frameworks.

## When to use

- Components must work in React, Vue, and plain HTML
- Design system team wants standards-based components
- Bundle size matters for embeddable widgets

## Workflow

1. Define components with @customElement, @property for public API (attributes), @state for internal reactive state
2. Render with html`` templates; use repeat directive with keys for lists, classMap/styleMap for dynamic classes
3. Style with static styles css`` and CSS variables for theming; expose parts
4. Emit composed+bubbling CustomEvents with detail payload for framework wrappers to listen
5. Generate React wrappers or document property-vs-attribute binding differences per framework
6. Publish ESM with types (custom-elements.json manifest) and test in plain HTML page first

### Example: Lit component

```
@customElement('my-btn') class MyBtn extends LitElement{
 @property() label=''; render(){return html`<button>${this.label}</button>`;}}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Component works in plain HTML without framework
- [ ] Property changes re-render efficiently
- [ ] Events cross shadow boundary to host listeners

## Pitfalls

- Mutating array/object state in place without reassignment/requestUpdate
- Forgetting composed:true so events stop at shadow root
- Attribute/property type mismatch (boolean, object via attribute)

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.

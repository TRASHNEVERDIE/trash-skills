---
name: web-components-shadow-dom
description: Build encapsulated custom elements with Shadow DOM, slots, CSS custom properties, and proper lifecycle cleanup.
---

# Web Components Shadow Dom

Build encapsulated custom elements with Shadow DOM, slots, CSS custom properties, and proper lifecycle cleanup.

## When to use

- Widget must embed in unknown host pages without style collisions
- Design system needs framework-agnostic components
- Third-party embed script isolation required

## Workflow

1. Define element with customElements.define, attachShadow({mode:'open'}), render template into shadow root
2. Expose styling API via CSS custom properties and ::part() for intentional customization; document both
3. Use <slot> for light-DOM content projection; listen slotchange for dynamic children
4. Observe attributes via observedAttributes/attributeChangedCallback; reflect properties carefully avoiding loops
5. Clean up listeners/observers in disconnectedCallback; handle reconnect
6. Make it form-associated (ElementInternals) if it must participate in forms/validation, or document limitation

### Example: Custom element

```
class MyCard extends HTMLElement{constructor(){super();this.attachShadow({mode:'open'}).innerHTML=`<style>:host{display:block}</style><slot></slot>`;}}
customElements.define('my-card',MyCard);
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Host page styles do not leak in, component styles do not leak out
- [ ] Slots project and update content correctly
- [ ] Disconnect/reconnect leaves no duplicate listeners

## Pitfalls

- Using global CSS selectors expecting to pierce shadow DOM
- Not cleaning intervals/observers on disconnect
- Duplicate define() registration throwing on double embed

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.

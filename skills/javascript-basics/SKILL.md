---
name: javascript-basics
description: Write clear JavaScript for web pages and Node, covering DOM, events, and async code.
---

# JavaScript Basics

JavaScript powers interactive pages, small browser games, and Node tools. Master
variables, functions, arrays, DOM events, and promises before frameworks.

## When to use

- Adding interactivity to a portfolio or landing page
- Building a browser mini-game or calculator
- Fetching public data with `fetch` and showing it
- Writing a small Node script or bot backend
- Fixing console errors in existing page code

## Workflow

1. **Set up a sandbox.**
   One HTML file plus one JS file; open DevTools console and keep it visible.
2. **Learn core types.**
   Numbers, strings, booleans, arrays, objects; practise `map`, `filter`, `find`,
   `reduce`.
3. **Write pure functions first.**
   Input in, output out, no DOM access; these are easy to test in console.
4. **Touch the DOM deliberately.**
   Select with `querySelector`, change `textContent`, toggle classes instead of inline
   styles.
5. **Handle events.**
   Use `addEventListener`; prevent default form submits; debounce rapid input.
6. **Go async correctly.**
   Use `async/await` with `try/catch`; always handle loading and error states in UI.
7. **Validate user input.**
   Trim strings, check ranges, show friendly error messages near the field.
8. **Split files as it grows.**
   Separate data, logic, and UI rendering; use ES modules with `type="module"`.

## Quality checks

- [ ] No errors or warnings left in the console
- [ ] Buttons work with keyboard as well as mouse/touch
- [ ] Slow or failed network requests show a message, not a blank page
- [ ] Code reads top-to-bottom without mystery globals

## Pitfalls

- Using `innerHTML` with untrusted input, which enables XSS
- Forgetting `await` and debugging a Promise instead of its value
- Mutating arrays shared elsewhere; prefer copies with spread syntax
- Comparing with `==` instead of `===`

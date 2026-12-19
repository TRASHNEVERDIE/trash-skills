---
name: html-css-building
description: Build semantic, responsive web pages with modern CSS layout and accessible styling.
---

# HTML and CSS Building

Good HTML gives structure and meaning; Flexbox and Grid handle layout without hacks.
Design mobile-first, since most Indonesian visitors browse on phones.

## When to use

- Making a portfolio, link-in-bio, or product landing page
- Styling a small web game or tool interface
- Fixing layout that breaks on small screens
- Improving accessibility and loading speed of a page

## Workflow

1. **Sketch the structure.**
   List header, main sections, and footer before writing any code.
2. **Write semantic HTML.**
   Use `header`, `nav`, `main`, `section`, `article`, `footer`; one `h1` per page.
3. **Add real content early.**
   Real headings and text reveal layout problems lorem ipsum hides.
4. **Style mobile-first.**
   Base styles for about 360px width, then `min-width` media queries for larger
   screens.
5. **Use Flexbox for rows.**
   Navigation, button groups, and card footers; use `gap` instead of margins.
6. **Use Grid for page areas.**
   Card galleries and dashboards; auto-fit with minmax is a strong default.
7. **Define design tokens.**
   CSS variables for colours, spacing, and radius so themes stay consistent.
8. **Check accessibility.**
   Alt text, label every input, visible focus states, contrast at least 4.5:1 for text.
9. **Optimise images.**
   Resize and compress, use modern formats, set width/height to avoid layout shift.

## Quality checks

- [ ] Page works at 360px, 768px, and desktop widths without horizontal scroll
- [ ] Tab key reaches every link and button in a sensible order
- [ ] Text remains readable when zoomed to 200%
- [ ] Images have alt text and do not distort

## Pitfalls

- Div soup with no headings or landmarks
- Fixed pixel widths that overflow phones
- Colour-only meaning, such as red text with no icon or label
- Copying huge CSS frameworks for a one-page site

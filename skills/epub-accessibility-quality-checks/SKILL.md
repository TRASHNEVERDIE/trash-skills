---
name: epub-accessibility-quality-checks
description: "Check an EPUB for accessibility, navigation, image descriptions, and reading-order quality across devices."
---

# Epub Accessibility Quality Checks

An accessible EPUB serves blind readers, commuters enlarging text, and everyone
searching inside the book. Semantic structure, not visual styling, is what assistive
technology reads.

## When to use

- An ebook looks fine but screen readers mangle it
- You need navigation, alt text, and heading order verified
- Retailers flag accessibility metadata as incomplete

## Workflow

1. **Use semantic headings in order.**
   Chapter titles as headings, sections nested correctly, never styled paragraphs pretending to be structure.
2. **Write alt text that carries meaning.**
   Describe what an image contributes, mark decorative images as such, and never repeat the caption word for word.
3. **Build a linked table of contents.**
   Every chapter and major section reachable by navigation, with labels matching the headings readers land on.
4. **Check reading order and page breaks.**
   Sidebars, footnotes, and tables must appear where they make sense when read linearly by assistive technology.
5. **Test with real tools.**
   Validate the file, then read samples with a screen reader and at large font sizes on a phone and e-reader.
6. **Declare accessibility metadata honestly.**
   State features the book actually has, such as alt text and navigation, so stores and libraries can surface them.

## Quality checks

- Headings are semantic and correctly nested
- Images have meaningful alt text or decorative marking
- Navigation reaches every major section
- File passes validation and screen-reader sampling

## Pitfalls

- Scanned page images sold as an ebook
- Alt text reading image dot jpg or repeating captions
- Tables that collapse into nonsense when read aloud
- Accessibility claims the file does not support

## Worked mini-example

A history EPUB passes visual checks but its maps lack alt text and footnotes read before
the chapters they belong to, both caught by a screen-reader pass.

## Deliverable

An accessibility checklist, alt-text pass, navigation test, and honest accessibility
metadata.

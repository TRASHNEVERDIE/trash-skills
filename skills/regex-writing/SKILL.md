---
name: regex-writing
description: Write readable regular expressions for search, replace, and validation tasks.
---

# Regex Writing

Regex finds patterns in text: phone formats, dates, hashtags, log lines. Powerful and
easy to overdo, so build patterns piece by piece and test on real examples.

## When to use

- Cleaning messy text or renaming files by pattern
- Validating formats like dates or simple codes
- Extracting fields from logs or messages
- Bulk find-and-replace in an editor

## Workflow

1. **Collect examples first.**
   List strings that should match and near-misses that must not.
2. **Anchor when validating.**
   Use `^` and `$` so partial matches do not sneak through.
3. **Build in pieces.**
   Character classes, quantifiers, groups; test each addition immediately.
4. **Use named groups.**
   Named capture groups document themselves better than numbered groups.
5. **Escape literal characters.**
   Dots, plus signs, and brackets need backslashes to mean themselves.
6. **Prefer specific over greedy.**
   A negated class beats `.*` between separators; watch catastrophic backtracking.
7. **Test edge cases.**
   Empty string, very long input, Unicode names, unexpected separators.
8. **Comment complex patterns.**
   Verbose mode with comments, or a note explaining each part.
9. **Know when to stop.**
   Parsing HTML or nested structures needs a real parser, not regex.

## Quality checks

- [ ] All should-match examples pass, all should-not examples fail
- [ ] Pattern runs fast on the longest realistic input
- [ ] A teammate can read it with the comments
- [ ] Validation also happens server-side for important data

## Pitfalls

- Copying a giant email regex nobody understands
- Greedy `.*` swallowing half the document
- Forgetting flags: case-insensitive, multiline, global
- Using regex to parse HTML or JSON

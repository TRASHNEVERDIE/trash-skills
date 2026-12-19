---
name: json-data-handling
description: Parse, transform, and validate JSON data safely in scripts and apps.
---

# JSON Data Handling

JSON moves data between APIs, configs, and apps. Treat it as untrusted input: parse
defensively, validate shape, and transform with clear steps.

## When to use

- Reading API responses in a bot or website
- Config files for your own tools
- Converting data between CSV, JSON, and spreadsheets
- Saving game or app state

## Workflow

1. **Parse with error handling.**
   Wrap parsing in try/catch; report the position of syntax errors clearly.
2. **Inspect the shape first.**
   Print keys and sample values before writing transformation code.
3. **Validate required fields.**
   Check presence and types; fail with a message naming the bad field.
4. **Transform in small steps.**
   Map, filter, rename fields one stage at a time; keep intermediate results.
5. **Handle numbers and dates.**
   JSON has no date type; store ISO 8601 strings, beware float money.
6. **Write atomically.**
   Write to a temp file then rename, so crashes do not corrupt data.
7. **Pretty-print for humans.**
   Indent config files; minify only when size truly matters.
8. **Version your format.**
   Add a version field to saved data so future migrations are possible.
9. **Never eval JSON.**
   Use a real parser; eval on data is a security hole.

## Quality checks

- [ ] Malformed JSON produces a clear error, not a crash loop
- [ ] Missing or extra fields are handled deliberately
- [ ] Round-trip load-save preserves all data
- [ ] Large files are streamed instead of loaded whole

## Pitfalls

- Assuming field order or that optional fields always exist
- Storing secrets in JSON committed to Git
- Hand-editing JSON without validating afterwards
- Using trailing commas or comments in strict JSON

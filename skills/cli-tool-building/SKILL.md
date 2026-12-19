---
name: cli-tool-building
description: Build small command-line tools with clear arguments, help text, and exit codes.
---

# CLI Tool Building

A good CLI feels obvious: `--help` explains everything, errors say how to fix them, and
it composes with other tools through stdin, stdout, and exit codes.

## When to use

- Wrapping a script you run often into a tidy command
- A file organiser, converter, or report generator
- Tools for your own workflow on PC or Termux
- Learning argument parsing properly

## Workflow

1. **Define the interface first.**
   Command name, subcommands, flags, and one example per feature.
2. **Use an argument parser.**
   `argparse` in Python or equivalent; never parse argv by hand.
3. **Write helpful help text.**
   Description, examples, and what each flag does in plain language.
4. **Support dry-run for mutations.**
   Anything that deletes or overwrites previews first or asks confirmation.
5. **Separate stdout and stderr.**
   Results to stdout, logs to stderr; add quiet and verbose options.
6. **Return meaningful exit codes.**
   Zero for success, non-zero for failure; chaining scripts depend on it.
7. **Validate inputs early.**
   Check files exist and values are in range before doing work.
8. **Package it simply.**
   Entry point script, README with install steps, a version flag.
9. **Test like a user.**
   Fresh terminal, wrong flags, missing files, paths with spaces.

## Quality checks

- [ ] `--help` alone teaches a new user the basics
- [ ] Bad input fails fast with a fix-it message
- [ ] Tool works when piped and in scripts, not just interactively
- [ ] Destructive actions need explicit confirmation or flag

## Pitfalls

- Silent success and silent failure looking identical
- Hard-coded paths that only work on your machine
- Colour codes breaking piped output; detect TTY first
- Reinventing flags that clash with conventions like `-h`

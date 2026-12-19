---
name: python-scripting
description: Write small, reliable Python scripts for files, data, and everyday automation.
---

# Python Scripting

Python is ideal for quick tools: renaming files, cleaning spreadsheets, or preparing
content folders. Keep scripts small, readable, and safe to rerun.

## When to use

- Renaming, sorting, or backing up batches of files
- Cleaning CSV or text data before editing or uploading
- Repeating a boring manual calculation or report
- Prototyping an idea before building a full app
- Automating your own local tasks on PC or phone

## Workflow

1. **Define the job in one sentence.**
   Write input, output, and what must never be overwritten.
2. **Check the environment.**
   Confirm Python version with `python --version`; use only standard library first.
3. **Create a project folder.**
   Keep script, sample input, and output separate; add a short README.
4. **Work on copies first.**
   Copy a few sample files into `samples/` and test there, never on originals.
5. **Write in small functions.**
   One function per job: read, transform, write; name them with verbs.
6. **Handle paths safely.**
   Use `pathlib.Path`, avoid hard-coded absolute paths, create output folders as
   needed.
7. **Add a dry-run mode.**
   Print planned changes before applying them; require a flag like `--apply` to mutate.
8. **Log what happened.**
   Print counts and filenames changed; save a simple log for large batches.
9. **Test edge cases.**
   Empty folder, duplicate names, spaces in filenames, missing file.

## Quality checks

- [ ] Script runs twice without duplicating or corrupting output
- [ ] Dry-run output matches what apply mode actually does
- [ ] Errors explain which file failed and why, not just a traceback
- [ ] No passwords or tokens hard-coded; read secrets from environment variables

## Pitfalls

- Deleting or overwriting originals without a backup or dry-run
- Using `os.system` with unsanitised filenames
- Installing random packages when the standard library suffices
- Assuming files are sorted or names are unique

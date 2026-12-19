---
name: open-source-licensing-basics
description: Understand common open-source licenses and comply when using or releasing code.
---

# Open Source Licensing Basics

General education only, not legal advice. Open source means licensed for use under conditions; the
conditions differ sharply between permissive and copyleft licenses.

## When to use

- Adding a library to an app or website
- Releasing your own project publicly
- Copying code snippets into commercial work
- Employer asks about license obligations
- Combining projects with different licenses

## Workflow

1. **Identify every license.**
   Read the LICENSE file of each dependency; no license means default copyright, not free to use.
2. **Know the families.**
   MIT/BSD/Apache are permissive with attribution; GPL/LGPL/AGPL add copyleft sharing obligations.
3. **Keep notices intact.**
   Preserve copyright and license texts in distributions as each license requires.
4. **Watch copyleft triggers.**
   Distributing or, for AGPL, network-serving modified code can require offering source under the same license.
5. **Track dependencies.**
   Maintain a list of components, versions, and licenses; re-check when adding new ones.
6. **Choose your release license.**
   Match goals: adoption (MIT/Apache), sharing alike (GPL), or dual licensing with advice.
7. **Respect trademarks.**
   Open-source licenses rarely grant rights to project names and logos.
8. **Get advice when stakes rise.**
   Commercial distribution, acquisitions, and license conflicts warrant qualified counsel.

## Quality checks

- [ ] Dependency license inventory maintained
- [ ] Notices preserved in shipped product
- [ ] Copyleft obligations understood before distribution
- [ ] Own project has a clear LICENSE file
- [ ] No unlicensed code copied into the product

## Pitfalls

- Assuming public GitHub code is free to copy
- Removing license headers to 'clean up' files
- Mixing GPL code into a closed product unknowingly
- Using a project's logo as your own branding
- Treating this guide as legal advice for a release

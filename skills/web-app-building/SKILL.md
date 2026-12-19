---
name: web-app-building
description: Build a small web app end to end, from scope and data model through implementation, testing, and deployment.
---

# Web App Building

## When to use

Use this skill to build a small web application: a tool, dashboard,
booking form, catalog, tracker, or internal utility. It covers the
full path from idea to a deployed, usable product.

For a static informational page, a simpler approach may suffice.
For large systems with many teams, add formal architecture review.

## Workflow

### 1. Define the smallest useful version

- Write the core job in one sentence: who does what, and why.
- List must-have features for version one. Move everything else to
  a later list, visibly, so scope stays honest.
- Identify the primary user flow: the path taken most often.
- Decide what success looks like: a task completed, time saved, an
  order placed.

Resist building accounts, settings, and admin panels before the core
flow works, unless they are the core flow.

### 2. Choose a boring, suitable stack

Pick tools the builder knows or can learn quickly, with good
documentation and easy hosting. Consider:

- Frontend approach: server-rendered pages or a single-page app.
- Backend and database needs, or whether storage can be simpler.
- Authentication requirements and who manages users.
- Hosting cost, deployment simplicity, and backup options.

Novel technology is a risk budget. Spend it only where it buys a
real advantage for this app.

### 3. Model the data

- List entities and their fields in plain language first.
- Define relationships and what must never be duplicated.
- Decide validation rules: required fields, formats, ranges.
- Plan for deletion, editing, and audit needs early; retrofitting
  them is painful.

Sketch the main screens against the data model. If a screen needs
data the model lacks, fix the model before coding.

### 4. Build the core flow first

Implement the primary flow end to end with real data storage, even
if styling is plain. A working ugly flow teaches more than polished
mock screens. Then add secondary features in order of user value.

Structure code so business logic is separate from display code.
Future changes should not require hunting through templates.

### 5. Handle the unglamorous essentials

- Input validation on both client and server. Never trust the
  browser.
- Authentication and authorization checks on every protected action.
- Error messages that say what happened and what to do next.
- Empty states, loading states, and slow-network behavior.
- Accessibility basics: labels, focus order, contrast, keyboard use.
- Responsive layout tested at phone width, not just desktop.

### 6. Test as you go

- Test the core flow manually after each meaningful change.
- Add automated tests for critical logic: calculations, permissions,
  and data rules.
- Test edge cases: empty input, very long text, duplicate entries,
  expired sessions, and double submissions.
- Check behavior when external services are down, if any are used.

### 7. Deploy early

Deploy a minimal version to the real hosting environment before the
app is finished. Early deployment surfaces configuration, domain,
and performance issues while they are cheap to fix.

- Use environment variables for configuration and secrets.
- Enable HTTPS.
- Set up database backups and confirm a restore works.
- Add basic logging and error visibility.

### 8. Iterate from real use

Watch real users, or use the app yourself for its actual job.
Fix friction in the core flow before adding features. Keep a short
changelog so users know what changed.

## Quality checks

- Can a new user complete the core task without instructions?
- Does every form validate and explain errors clearly?
- Are permissions enforced on the server, not just hidden in UI?
- Does it work on a mid-range phone over a slow connection?
- Are backups running and restorable?
- Is there a way to know when it breaks in production?

## Common pitfalls

- Building features in the order they are fun, not valuable.
- Over-engineering for hypothetical scale.
- Storing secrets in code or in the frontend bundle.
- Skipping backups until after the first data loss.
- Designing only for desktop and patching mobile later.
- Adding dependencies for trivial tasks, increasing maintenance.
- Launching without a plan for updates and support.

## Handoff and maintenance

Document how to run, deploy, and back up the app in a short README.
Note key decisions and known limitations. A small app that is easy
to maintain beats a clever one nobody dares to touch.

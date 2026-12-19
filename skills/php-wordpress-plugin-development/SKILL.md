---
name: php-wordpress-plugin-development
description: Develop WordPress plugins with hooks, settings APIs, nonces, and clean uninstall behavior.
---

# PHP Wordpress Plugin Development

Develop WordPress plugins with hooks, settings APIs, nonces, and clean uninstall behavior.

## When to use

- The task involves php wordpress plugin development and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Namespace everything and prefix options, hooks, and tables so the plugin cannot collide with others.
2. Register activation and deactivation hooks to create tables and defaults, and clean up fully on uninstall.
3. Use the Settings API for options pages so sanitization and capability checks come built in.
4. Verify nonces and user capabilities on every form handler and AJAX endpoint, without exception.
5. Escape all output with esc_html, esc_attr, and esc_url according to context, even for trusted data.
6. Enqueue scripts and styles through wp_enqueue with versioning instead of hardcoding tags in templates.
7. Prepare every database query with placeholders; never interpolate user input into SQL strings.
8. Test against the current and previous WordPress versions and with a default theme before release.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Missing capability checks that let subscribers trigger admin actions.
- Unescaped output creating stored cross-site scripting holes.
- Direct file includes and global function names that clash with other plugins.
- Leaving options and tables behind after uninstall.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.

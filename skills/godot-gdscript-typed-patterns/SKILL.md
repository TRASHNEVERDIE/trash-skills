---
name: godot-gdscript-typed-patterns
description: Write maintainable typed GDScript in Godot with static types, enums, signals, and clear class structure.
---

# Godot GDScript Typed Patterns

Write maintainable typed GDScript in Godot with static types, enums, signals, and clear class structure.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- GDScript files grew into untyped spaghetti that breaks silently.
- Autocomplete and error checking are missing because types are absent.
- A team needs conventions for naming, signals, and exports.

## Inputs to gather

- Godot version (3.x vs 4.x syntax differences)
- Core classes and their responsibilities
- Style rules the team agrees to enforce

## Workflow

1. **Type everything public.** Annotate variables, parameters, and return types; use typed arrays and dictionaries where possible.
2. **Use class_name sparingly.** Register only truly global types; prefer preload for local dependencies.
3. **Define enums for states.** Replace magic strings/ints with enums for state, damage type, and teams.
4. **Order code consistently.** Signals, enums, constants, exports, public vars, private vars, then functions in lifecycle order.
5. **Prefer signals up, calls down.** Parents call children directly; children emit signals instead of reaching up the tree.
6. **Use @export with ranges.** Export tuning values with @export_range and groups so designers see safe limits.
7. **Enable warnings as errors.** Turn on untyped and unused warnings in project settings during development.

## Quality checks

- [ ] Editor catches type errors before runtime.
- [ ] No node path strings scattered across scripts; use unique names or exports.
- [ ] Functions fit on one screen and do one job.
- [ ] New team members can predict where code lives.

## Pitfalls

- Typing everything except the one dictionary that carries game state.
- Circular class_name dependencies causing parse errors.
- Using get_node with long fragile paths in _process.
- Ignoring warnings until hundreds accumulate.

**Deliverable:** A typed GDScript style guide applied across core scripts with warnings clean.

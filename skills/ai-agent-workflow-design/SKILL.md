---
name: ai-agent-workflow-design
description: Design AI agent workflows with clear steps, tools, checkpoints, and stop conditions.
---

# Ai Agent Workflow Design

## When to use

- Automating a multi-step task
- Agents acting in other apps
- Replacing manual routine work

## Workflow

1. Map the workflow manually first, including exceptions.
2. Give the agent one job with a defined done state.
3. Limit tools and permissions to the minimum needed.
4. Insert human checkpoints before irreversible actions.
5. Define stop conditions: budget, time, error count.
6. Log every action for later audit.
7. Test on harmless data before real accounts.
8. Review logs weekly and tighten the design.

## Quality checks

- Done state and stop conditions defined
- Permissions minimal and scoped
- Checkpoints before irreversible steps
- Full action log available

## Pitfalls

- Vague goals with broad permissions
- No budget or loop limits
- Agent sending messages unreviewed
- Testing directly on live accounts

## Notes

- Keep a human responsible for the final result; AI drafts, you decide.
- Protect private data: share only what the task truly needs.
- Record what worked so the next run starts from evidence, not memory.
- If output conflicts with a trusted source, the source wins.
- Revisit this workflow when tools, rules, or audience change.

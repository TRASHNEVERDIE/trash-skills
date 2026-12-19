---
name: multi-agent-handoff-protocols
description: Design multi-agent handoffs with explicit state, ownership, acceptance criteria, and failure escalation.
---

# Multi Agent Handoff Protocols

Design multi-agent handoffs with explicit state, ownership, acceptance criteria, and failure escalation.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Several agents share a workflow
- Context is lost between them
- Loops and duplicated work occur

## Workflow
1. **Define roles and ownership.** Each agent owns specific decisions; one agent accountable for final output.
   - Note the inputs and assumptions used here before moving on.
2. **Specify handoff payload.** Goal, state, artifacts, constraints, open questions, acceptance criteria in structured form.
   - Save the evidence for this step where a reviewer can find it.
3. **Require acceptance checks.** Receiving agent validates payload completeness before starting; rejects with reasons.
   - If this step fails, stop and fix it rather than working around it.
4. **Bound loops.** Max handoffs/iterations, progress checks, escalation to human or lead agent.
   - Compare the output against the previous step for unexplained jumps.
5. **Share memory deliberately.** Common store with provenance; private scratchpads stay private unless promoted.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Handle partial failure.** Checkpoint state so failed agent work resumes without redoing completed steps.
   - Flag anything surprising here instead of smoothing it over.
7. **Trace end to end.** Single trace ID across agents, decisions, tool calls for debugging and audit.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Handoffs carry structured state.
- [ ] Loop limits and escalation defined.
- [ ] One owner for final output.
- [ ] Full trace across agents.

## Pitfalls
- Passing raw chat history as handoff.
- No acceptance criteria, silent bad inputs.
- Agents redoing each other's work.
- Unbounded agent-to-agent loops.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

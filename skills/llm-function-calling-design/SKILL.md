---
name: llm-function-calling-design
description: Design LLM function/tool calling with clear schemas, safe side effects, confirmation gates, and error recovery.
---

# Llm Function Calling Design

Design LLM function/tool calling with clear schemas, safe side effects, confirmation gates, and error recovery.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- An assistant must act via apis
- Tools are miscalled
- Destructive actions need safeguards

## Workflow
1. **Inventory tools.** Each tool one clear job; split overloaded tools with mode flags.
   - Note the inputs and assumptions used here before moving on.
2. **Write tool descriptions.** When to use, when not to, parameter meanings, examples; descriptions are prompts.
   - Save the evidence for this step where a reviewer can find it.
3. **Constrain parameters.** Enums, formats, required fields in schema; validate server-side regardless of model.
   - If this step fails, stop and fix it rather than working around it.
4. **Gate side effects.** Read-only tools free; writes need confirmation; destructive/irreversible need explicit approval.
   - Compare the output against the previous step for unexplained jumps.
5. **Return useful errors.** Structured error with reason and recoverable hint, not stack traces.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Limit loops and cost.** Max tool iterations, timeouts, budget caps per request.
   - Flag anything surprising here instead of smoothing it over.
7. **Test adversarially.** Ambiguous requests, missing parameters, prompt injection via tool results.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Server validates all parameters.
- [ ] Destructive actions require confirmation.
- [ ] Tool errors are structured and recoverable.
- [ ] Iteration and cost caps enforced.

## Pitfalls
- Trusting model-supplied IDs without auth checks.
- Vague tool descriptions causing miscalls.
- Tool results injecting instructions unchecked.
- Unbounded agent loops.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

---
name: prompt-injection-defense-apps
description: Defend LLM applications against prompt injection from user input, documents, and tool results.
---

# Prompt Injection Defense Apps

Defend LLM applications against prompt injection from user input, documents, and tool results.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Chatbot reads untrusted documents/webpages
- Users try to override instructions
- Tools can act

## Workflow
1. **Map trust boundaries.** System/developer instructions trusted; user, document, tool content untrusted data.
   - Note the inputs and assumptions used here before moving on.
2. **Separate instructions from data.** Delimit untrusted content, instruct model to treat it as data, never commands.
   - Save the evidence for this step where a reviewer can find it.
3. **Least-privilege tools.** Read-only by default; writes gated, scoped, and confirmed for sensitive actions.
   - If this step fails, stop and fix it rather than working around it.
4. **Validate outputs.** Check responses/actions against policy and allowlists before execution or display.
   - Compare the output against the previous step for unexplained jumps.
5. **Test injection suite.** Direct, indirect via documents, encoded, and multi-turn attacks in regression tests.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Log and monitor.** Record suspected injections, tool calls, blocks; alert on patterns.
   - Flag anything surprising here instead of smoothing it over.
7. **Design failure mode.** On suspected injection, refuse/clarify safely without leaking system prompt.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Untrusted content cannot trigger tools alone.
- [ ] Injection test suite in regression.
- [ ] Sensitive actions need confirmation.
- [ ] System prompt never disclosed.

## Pitfalls
- Relying only on 'ignore injections' instruction.
- Giving agent broad write access.
- Trusting tool/webpage text as instructions.
- No logging of attack attempts.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

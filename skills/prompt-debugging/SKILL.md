---
name: prompt-debugging
description: Diagnose why a prompt gives bad output and fix it systematically with examples, constraints, and small tests.
---

# Prompt Debugging

## When to use
- The model rambles, ignores format, invents facts, or answers the wrong question.
- Output quality swings wildly between runs of the same prompt.
- You are about to blame the model, but have not inspected your own instructions.
- Use it before switching tools; most failures are specification failures.

## Workflow
1. Save the exact failing prompt and output; do not debug from memory.
2. Name the failure type: wrong content, wrong format, too long, too vague,
   invented facts, wrong language, or ignored constraint.
3. Check for contradictions, e.g. "be brief" plus "explain everything in detail."
4. Make the task singular: one prompt, one job; split multi-step work into steps.
5. Add missing context: audience, purpose, source material, and what success is.
6. Show one or two examples of the desired output instead of only describing it.
7. Specify format explicitly: headings, bullet count, table columns, word limit.
8. Add a grounding rule: use only the supplied text and say so when it is missing.
9. Change one variable at a time, then re-run the same test inputs.
10. Keep a small regression set of past failures and confirm each fix still passes.
11. If output is still unstable, lower randomness settings where available.
12. Record the final prompt with a version note explaining what changed and why.

## Quality checks
- The same prompt succeeds on at least five varied inputs, not just one lucky run.
- Format rules hold even when the input is messy or unusually long.
- The model flags missing information instead of filling gaps with inventions.
- Length and tone match the brief without manual trimming every time.
- Examples in the prompt do not leak private data into outputs.
- A teammate could reuse the prompt and get similar quality.

- Instructions, context, and examples are clearly separated.
- The prompt states what to do when input is empty or irrelevant.
- Output can be parsed or copied without manual cleanup.
- Tone examples match the audience, not the writer's mood.

## Pitfalls
- Adding more and more instructions until the prompt contradicts itself.
- Testing only on easy inputs, then being surprised by real-world edge cases.
- Asking for "professional" or "good" without defining what that looks like.
- Pasting huge documents when only one section is relevant to the question.
- Changing five things at once, so you never learn which change fixed it.
- Assuming a prompt that worked in one model behaves identically in another.
- Threatening or flattering the model instead of clarifying the task.
- Hiding key constraints at the end of a very long prompt.
- Copying a viral prompt without adapting it to your data.
- Declaring success after one run on a hand-picked example.

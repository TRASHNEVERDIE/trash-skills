---
name: prompt-engineering
description: Write clear, effective prompts for AI tools that produce usable results on the first tries.
---

# Prompt Engineering

## When to use

- Asking an AI assistant to write, code, analyze, summarize, or plan.
- Generating images or other media where details matter.
- Building a reusable template for a task you repeat often.
- A previous prompt gave vague, wrong, or off-format results.

## The core idea

A good prompt removes guesswork. The model should not have to infer who
the result is for, what form it takes, or what "good" means here.
State those things, then let the model do the work inside the frame
you set.

## Workflow

### 1. Define the task in one sentence

Start with a direct instruction: "Write a product description",
"Debug this function", "Summarize this article for a beginner".
If you cannot state the task in one sentence, split it into steps and
prompt them one at a time.

### 2. Give context that changes the answer

- Audience: who will read or use the result, and what they already know.
- Purpose: what decision or action the result supports.
- Background facts the model cannot know: your constraints, your data,
  what you already tried.
- Source material to work from, pasted or attached, when accuracy to
  that material matters.

Leave out context that does not change the output; extra text dilutes
the parts that matter.

### 3. Specify the output format

- Length: words, paragraphs, bullet count, or a time limit for audio.
- Structure: headings, a table with named columns, steps, or code only.
- Tone and register: formal, friendly, technical, playful.
- Language, if it might otherwise be assumed wrong.
- What to exclude: no introduction, no disclaimers, no invented facts.

An example of the desired format, even a short skeleton, beats a long
description of it.

### 4. Set quality criteria

- Name what a good result must include and what would make it wrong.
- For factual tasks, ask the model to flag uncertainty instead of
  guessing, and to stick to the provided source material.
- For code, state the language, version, libraries allowed, and how
  errors should be handled.

### 5. Iterate with specific feedback

- Treat the first answer as a draft. Point at the exact part that is
  off and say how it should change.
- "Shorter, keep the examples, drop the introduction" works better
  than "make it better".
- If the model keeps missing the point, rewrite the prompt with the
  missing context rather than repeating it louder.
- For complex tasks, ask for an outline or plan first, approve it,
  then ask for the full result section by section.

### 6. Save what works as a template

- Turn a successful prompt into a fill-in template with placeholders
  for the parts that change.
- Note which tool and settings it was tuned for; prompts do not always
  transfer unchanged between models.
- Keep a small library organized by task, and prune templates that
  stop producing good results.

## Example shape

```text
Task: Write a short announcement.
Audience: existing customers who use the mobile app.
Context: [paste the facts: what changed, when, what users must do]
Format: 3 short paragraphs, friendly tone, no technical jargon.
Must include: the date the change takes effect.
Avoid: apologizing more than once; promising features not listed above.
```

## Quality checks

- [ ] The task fits in one clear sentence at the start.
- [ ] Audience, purpose, and constraints are stated, not implied.
- [ ] Format, length, tone, and language are specified.
- [ ] Source material is included when accuracy depends on it.
- [ ] I said what to avoid, not only what to include.
- [ ] Feedback on drafts points at specific parts to change.

## Common pitfalls

- Vague requests like "write something good about marketing".
- Asking for five unrelated things in one prompt and getting all five
  done shallowly.
- Forgetting to paste the actual text, code, or data to work on.
- Assuming the model knows your situation, files, or previous chats.
- Accepting confident factual claims without checking important ones.
- Rewriting from scratch each time instead of saving a proven template.

---
name: cognitive-walkthrough-method
description: Apply cognitive walkthroughs to test whether first-time users can learn a flow by exploration, step by step.
---

# Cognitive Walkthrough Method

Apply cognitive walkthroughs to test whether first-time users can learn a flow by exploration, step by step.

## When to use

- Evaluating learnability for new or infrequent users
- Kiosks, onboarding, or safety-critical sequences
- No access to users but a rigorous expert method is needed

## Workflow

1. **Define the persona and goal** — a specific new user with stated knowledge; walkthroughs fail when the user is 'everyone'.
2. **List the correct action sequence** — every step the interface expects, including hidden prerequisites like account creation.
3. **Ask the four questions per step** — will the user try the right action, notice it, associate it with the goal, and see progress feedback?
4. **Record failure stories** — for each 'no', write the plausible wrong turn and why the interface invites it.
5. **Check knowledge demands** — flag steps requiring recall, jargon, or information from earlier screens without support.
6. **Fix learnability gaps** — labels, affordances, feedback, and error recovery targeted at the failed question, not generic polish.
7. **Re-walk the revised flow** — confirm fixes did not break later steps' assumptions.

## Quality checks

- [ ] User knowledge assumptions are explicit
- [ ] Every step answers all four walkthrough questions
- [ ] Failure stories are plausible, not contrived
- [ ] Feedback and progress visibility are checked
- [ ] Findings distinguish learnability from efficiency issues

## Pitfalls

- Walking through as an expert who already knows the flow
- Skipping steps the team considers 'obvious'
- Only checking the happy path
- Treating walkthrough results as user-test evidence

## Deliverable

A step-by-step walkthrough table with failure stories and learnability fixes.


## Notes

- Involve the people who must act on the outcome from the start, not at the readout.
- Separate observation, interpretation, and recommendation in every artifact.
- Adapt depth to risk: high-stakes, irreversible decisions deserve the full method.

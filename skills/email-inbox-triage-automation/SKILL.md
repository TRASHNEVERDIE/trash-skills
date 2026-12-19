---
name: email-inbox-triage-automation
description: Automate email triage with classification, priority rules, and draft replies while keeping humans in control of sending.
---

# Email Inbox Triage Automation

Automate email triage with classification, priority rules, and draft replies while keeping humans in control of sending.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A shared inbox drowns in routine mail
- Urgent messages wait
- Replies vary in quality

## Workflow
1. **Categorize from history.** Sample past mail; define categories (billing, support, sales, spam) with examples.
   - Note the inputs and assumptions used here before moving on.
2. **Set priority rules.** Sender importance, keywords, deadlines, VIP domains; urgent path bypasses batching.
   - Save the evidence for this step where a reviewer can find it.
3. **Auto-label, do not auto-delete.** Classification moves/labels mail; deletion stays human until precision proven.
   - If this step fails, stop and fix it rather than working around it.
4. **Draft, do not send.** Generate reply drafts from approved templates/knowledge; human approves sending.
   - Compare the output against the previous step for unexplained jumps.
5. **Escalate low confidence.** Ambiguous or sensitive mail goes to human queue untouched.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Protect privacy.** Redact or restrict access to sensitive categories; log who viewed what.
   - Flag anything surprising here instead of smoothing it over.
7. **Measure and tune.** Track category precision, time-to-first-response, draft edit rate; retrain rules monthly.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Urgent mail surfaces within minutes.
- [ ] Drafts require human send approval.
- [ ] Misclassification rate sampled.
- [ ] Sensitive categories access-controlled.

## Pitfalls
- Auto-sending AI replies unreviewed.
- Rules deleting mail permanently.
- Training on inbox containing credentials.
- No fallback when classifier is unsure.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

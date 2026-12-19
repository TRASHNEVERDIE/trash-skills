---
name: incident-postmortem-backend
description: Write blameless backend incident postmortems with timeline, root cause, and tracked action items.
---

# Incident Postmortem Backend

Write blameless backend incident postmortems with timeline, root cause, and tracked action items.

## When to use

- Outage or data issue resolved and review is due.
- Same incident keeps recurring.

## Workflow

1. Build timeline from logs/metrics/alerts with timestamps: detection, escalation, mitigation, resolution.
2. State impact quantitatively: users affected, duration, error budget consumed, data loss if any.
3. Find root cause with 5-whys past 'human error' to process/system gaps that allowed it.
4. Credit what worked: alerts, rollback, communication; note what slowed response.
5. Create action items with owner and due date, prioritized; track to completion in next review.
6. Share postmortem widely; blameless language focuses on systems, not individuals.

## Example

```text
Timeline: 10:02 alert, 10:09 rollback started, 10:17 errors normal
```

## Quality checks

- [ ] Timeline sourced from data.
- [ ] Impact quantified.
- [ ] Actions owned and dated.
- [ ] Blameless tone maintained.

## Pitfalls

- Postmortem as blame document.
- Action items without owners.
- Root cause stops at 'developer mistake'.
- Never revisiting overdue actions.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.

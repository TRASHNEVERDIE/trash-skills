---
name: email-deliverability-reputation-repair
description: Repair email sender reputation after spam complaints or bounces by cleaning lists, fixing authentication, and ramping volume gradually.
---

# Email Deliverability Reputation Repair

Repair email sender reputation after spam complaints or bounces by cleaning lists, fixing authentication, and ramping volume gradually.
Work from real numbers and real buyer behaviour, and keep every claim
you publish provable from the product, price, or policy behind it.

## When to use

- Open rates collapsed, mail lands in spam, or the provider issued a warning.
- A purchased or old list was mailed and bounces spiked.
- Never buy lists or mail people without consent; reputation repair starts with permission.

## Workflow

1. Check authentication first: SPF, DKIM, and DMARC alignment on the sending domain and subdomain.
2. Separate marketing and transactional streams onto different subdomains so one cannot poison the other.
3. Suppress hard bounces, spam complainers, and addresses with no engagement in 180 days.
4. Review recent campaigns for complaint triggers: misleading subject lines, hidden unsubscribe, sudden volume jumps.
5. Make unsubscribe one click and honour it immediately across all lists.
6. Restart with the most engaged segment at reduced volume, increasing gradually while monitoring complaints.
7. Use postmaster tools from major mailbox providers to watch domain and IP reputation weekly.
8. Set permanent guardrails: bounce and complaint thresholds that pause sending automatically.

## Quality checks

- SPF, DKIM, and DMARC verified aligned.
- Unengaged and bounced addresses suppressed.
- Ramp plan starts with most engaged segment.
- Automatic pause thresholds configured.

## Pitfalls

- Mailing a purchased list to fix low volume.
- Hiding the unsubscribe link to protect list size.
- Sending at full volume immediately after a block.
- Using deceptive subject lines that spike complaints.

## Deliverables

- Authentication check results.
- Suppression rules and counts.
- Volume ramp schedule.
- Reputation monitoring routine.

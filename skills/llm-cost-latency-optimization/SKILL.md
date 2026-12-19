---
name: llm-cost-latency-optimization
description: Optimize LLM application cost and latency with model routing, caching, prompt trimming, and streaming.
---

# Llm Cost Latency Optimization

Optimize LLM application cost and latency with model routing, caching, prompt trimming, and streaming.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Api bills grow with usage
- Responses feel slow
- Quality must not drop silently

## Workflow
1. **Profile spend and latency.** Cost per request/user/feature, token distribution, p50/p95 latency breakdown.
   - Note the inputs and assumptions used here before moving on.
2. **Route by difficulty.** Small/fast model for classification/simple tasks, large model only where eval shows need.
   - Save the evidence for this step where a reviewer can find it.
3. **Trim prompts.** Remove redundant context, compress history, retrieve fewer better chunks; measure quality delta.
   - If this step fails, stop and fix it rather than working around it.
4. **Cache aggressively.** Exact and semantic caching for repeated queries; respect freshness/privacy in cache keys.
   - Compare the output against the previous step for unexplained jumps.
5. **Stream and parallelize.** Stream tokens for perceived speed; parallel independent calls; set timeouts.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Cap runaway usage.** Per-user/feature budgets, max tokens, loop limits, alerts on anomalies.
   - Flag anything surprising here instead of smoothing it over.
7. **Verify quality after cuts.** Eval set must pass after each optimization; track cost per successful task.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Cost per successful task tracked.
- [ ] Quality eval passes post-optimization.
- [ ] Cache respects privacy/freshness.
- [ ] Budget alerts configured.

## Pitfalls
- Cutting context until answers degrade unmeasured.
- Caching personalized answers across users.
- Optimizing token price ignoring retries.
- No per-user abuse caps.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

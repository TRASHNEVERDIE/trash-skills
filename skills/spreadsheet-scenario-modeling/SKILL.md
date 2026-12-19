---
name: spreadsheet-scenario-modeling
description: Build spreadsheet scenario models with separated inputs, calculations, and outputs so what-if analysis stays auditable.
---

# Spreadsheet Scenario Modeling

Build spreadsheet scenario models with separated inputs, calculations, and outputs so what-if analysis stays auditable.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A decision needs best, base, worst cases
- Assumptions hide inside formulas
- Several people edit one model

## Workflow
1. **Separate three zones.** Inputs, calculations, outputs distinct; inputs in one styled colour.
   - Note the inputs and assumptions used here before moving on.
2. **Name key inputs.** Named ranges for price, volume, churn, cost so formulas read as logic.
   - Save the evidence for this step where a reviewer can find it.
3. **Build scenario switch.** Scenario table selected by INDEX/CHOOSE, not overwriting inputs.
   - If this step fails, stop and fix it rather than working around it.
4. **Keep formulas consistent.** One formula across periods; no hard-coded numbers or mixed units.
   - Compare the output against the previous step for unexplained jumps.
5. **Add checks.** Balance checks, must-equal-zero totals, out-of-range input flags.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Sensitize drivers.** One- and two-way data tables on inputs moving the answer most.
   - Flag anything surprising here instead of smoothing it over.
7. **Document and version.** Assumption sources, date, decision supported; snapshot before changes.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] One input change flows through all outputs.
- [ ] No hard-coded constants in calculations.
- [ ] Checks pass in every scenario.
- [ ] Assumptions have sources and dates.

## Pitfalls
- Overwriting inputs and losing base case.
- Pasting values over formulas.
- False precision from unknowable inputs.
- Presenting one scenario as forecast.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.

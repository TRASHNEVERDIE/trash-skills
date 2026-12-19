---
name: time-series-forecasting
description: Forecast a metric over time with backtests and honest uncertainty bands.
---

# Time Series Forecasting

Forecast a metric over time with backtests and honest uncertainty bands.

Use this skill to do the work carefully, show your evidence, and keep a human accountable for the final call. Disclose AI assistance where your audience or policy expects it, and never present generated or estimated material as verified fact.

## When to use

- Sales, demand, or traffic need a planning forecast
- Seasonality and holidays distort simple averages
- A team wants a single number for next quarter

## Workflow

1. Plot the full series first; mark promotions, outages, and regime changes
2. Choose granularity matching the decision (daily ops vs monthly budget)
3. Hold out the most recent period as a backtest before trusting any model
4. Start with naive and seasonal-naive baselines; beat them or stop
5. Add known future drivers (holidays, price changes) explicitly
6. Produce intervals (e.g. 50% and 90%) and plan to the band, not the point
7. Monitor actuals vs forecast and log misses with causes

## Quality checks

- [ ] Backtest error is reported on unseen recent data
- [ ] Forecast horizon matches how far patterns stay stable
- [ ] Intervals widen with horizon
- [ ] Assumptions are listed beside the chart

## Pitfalls

- Training on the future through leakage features
- Forecasting far beyond the data's memory
- Hiding a trend break inside a long average
- Presenting a point forecast as a promise

## Ethics and disclosure

- Use only data you have the right to use; minimise personal data and keep it in approved systems.
- State methods, limits, and uncertainty plainly so others can challenge the result.
- Do not use this workflow to deceive customers, patients, students, or colleagues.
- Keep a human owner who can explain, correct, or stop the output.

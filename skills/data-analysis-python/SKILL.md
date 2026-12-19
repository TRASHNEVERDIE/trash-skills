---
name: data-analysis-python
description: Analyse tabular data in Python with pandas, from cleaning and exploration to reproducible reports.
---

# Data Analysis with Python

## When to use

- Exploring a CSV, Excel, or database export to answer a question.
- Cleaning messy data: missing values, duplicates, inconsistent types.
- Aggregating, joining, and reshaping tables with pandas.
- Turning a one-off notebook into a reproducible script.
- Validating data quality before sharing results.

## Workflow

1. State the question and the decision it informs before touching data; note the grain of each table (one row per what?).
2. Set up a virtual environment, pin dependencies (`pandas`, `numpy`, plotting lib), and keep raw data read-only in a `data/raw/` folder.
3. Load data with explicit dtypes and date parsing; immediately check shape, columns, dtypes, and a few sample rows.
4. Profile quality: missing counts per column, duplicates, outliers, and impossible values (negative ages, future dates).
5. Clean in reproducible steps: standardise column names, fix types, handle missing values with a stated rule, and log row counts before/after each filter.
6. Explore with groupby aggregations and simple plots; sanity-check totals against known figures from the source system.
7. Join tables carefully: check key uniqueness on both sides and row counts after merging to catch many-to-many explosions.
8. Separate exploration (notebook) from the final pipeline (script with functions and a `main()`), so results can be rerun on fresh data.
9. Write outputs to `data/processed/` or a report file with the date, source, and filters used documented.
10. Summarise findings in plain language with caveats: sample size, missing data, and what the analysis cannot prove.

```python
import pandas as pd

orders = pd.read_csv(
    "data/raw/orders.csv",
    parse_dates=["created_at"],
    dtype={"order_id": "string", "user_id": "string"},
)

print(orders.shape)
print(orders.isna().sum())
print(orders.dtypes)

clean = (
    orders.drop_duplicates(subset="order_id")
    .query("total_cents >= 0")
    .assign(month=lambda d: d["created_at"].dt.to_period("M").dt.to_timestamp())
)

monthly = (
    clean.groupby("month", as_index=False)
    .agg(orders=("order_id", "count"), revenue=("total_cents", "sum"))
    .assign(revenue=lambda d: d["revenue"] / 100)
)

monthly.to_csv("data/processed/monthly_revenue.csv", index=False)
print(monthly)
```

## Quality checks

- [ ] Row counts are tracked through every filter and join.
- [ ] Totals reconcile with a known source figure or a manual spot-check.
- [ ] Missing-value handling is explicit, not silent `dropna()` everywhere.
- [ ] The pipeline reruns end-to-end on a fresh copy of the raw data.
- [ ] Outputs document source, date range, and definitions used.
- [ ] No personal data is exported beyond what the task requires.

## Pitfalls

- Editing raw data by hand, making results impossible to reproduce.
- Averaging averages or summing rates instead of recomputing from raw counts.
- Many-to-many merges silently multiplying rows and inflating totals.
- Treating missing values as zero without justification.
- Cherry-picking date ranges or filters that flatter the conclusion.
- Reporting correlation as causation in the summary.

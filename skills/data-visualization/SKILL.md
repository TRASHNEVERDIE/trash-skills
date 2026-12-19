---
name: data-visualization
description: Choose and build clear, honest charts that answer a specific question for a specific audience.
---

# Data Visualization

## When to use

- Presenting analysis results to a team, client, or the public.
- Choosing between bar, line, scatter, and other chart types.
- Building dashboards that people actually check.
- Fixing charts that are confusing, cluttered, or misleading.
- Exporting charts for reports, slides, or the web.

## Workflow

1. Write the one sentence the chart must prove or explore; if you cannot, the chart is not ready to build.
2. Match chart type to the question: bars for comparisons, lines for trends over time, scatter for relationships, histograms for distributions.
3. Sort bars by value (unless order is meaningful), start bar axes at zero, and label values directly instead of forcing legend lookups.
4. Reduce ink: remove chart borders, heavy gridlines, and 3D effects; keep only what helps reading the data.
5. Use colour with intent: one accent for the key series, grey for context, colourblind-safe palettes, and never colour alone to encode meaning.
6. Title charts with the takeaway ("Revenue grew 18% after the price change"), and subtitle the source, period, and unit.
7. Annotate important points (launches, outages, policy changes) directly on the chart instead of in a separate paragraph.
8. Check the chart at the size it will be seen: phone screen, slide, or printed page; increase font sizes accordingly.
9. Provide the underlying numbers as a table or download for anyone who needs exact values.
10. Get a fresh-eyes test: show the chart for five seconds and ask what they learned; fix anything they misread.

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
revenue = [42, 45, 44, 52, 58, 61]  # thousands

fig, ax = plt.subplots(figsize=(8, 4.5))
ax.plot(months, revenue, marker="o", linewidth=2, color="#2563eb")
for x, y in zip(months, revenue):
    ax.annotate(f"{y}k", (x, y), textcoords="offset points",
                xytext=(0, 8), ha="center", fontsize=9)

ax.set_title("Revenue grew steadily in the first half", loc="left")
ax.set_ylabel("Revenue (thousands)")
ax.set_ylim(0, 70)
ax.spines[["top", "right"]].set_visible(False)
ax.grid(axis="y", alpha=0.3)
fig.tight_layout()
fig.savefig("revenue.png", dpi=200)
```

## Quality checks

- [ ] A viewer can state the takeaway within five seconds.
- [ ] Axes are labelled with units; bar charts start at zero.
- [ ] Colour palette is colourblind-safe and meaning is not colour-only.
- [ ] Source, date range, and definitions are shown on or under the chart.
- [ ] Text is legible at final display size.
- [ ] Underlying data is available as a table or file.

## Pitfalls

- Pie charts with many slices where a sorted bar chart would be clearer.
- Truncated bar axes exaggerating small differences.
- Dual axes that imply a relationship between unrelated series.
- Rainbow palettes and red/green-only encoding.
- Too many series on one chart; split into small multiples instead.
- Decorative 3D, shadows, and icons that distort the values.

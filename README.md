# New-Wheels SQL Business Analysis

**Tools:** SQL · SQLite &nbsp;|&nbsp; **Type:** Business Intelligence / Data Analysis

---

## Overview

New-Wheels is a vehicle resale company offering end-to-end services from vehicle listing to delivery and after-sales support. The company faced steadily declining sales and worsening customer feedback. Leadership requested a **quarterly business report** to diagnose the root causes and inform corrective action.

This project simulates a real-world data analyst task: writing SQL queries against a relational database, extracting KPIs, and delivering actionable business recommendations.

---

## Key Findings

| Metric | Finding |
|---|---|
| Total customers | 994 |
| Total net revenue | $124,714,086 |
| Order volume decline | **−36%** from Q1 to Q4 (310 → 199 orders) |
| Revenue decline | **−41%** from Q1 to Q4 ($39.4M → $23.3M) |
| Customer dissatisfaction | Rose from **22% in Q1 to 60% in Q4** |
| Average shipping time | Deteriorated from **57 days (Q1) to 174 days (Q4)** |
| Top vehicle maker | Chevrolet (83 customers) |

> **Root cause identified:** The sharp increase in shipping time (57 → 174 days) strongly correlates with the decline in customer satisfaction and order volume, suggesting operational/logistics failures as the primary driver of business deterioration.

---

## Business Recommendations

1. **Fix logistics first** — Shipping time tripled over the year; optimizing supply chain and logistics partnerships is the highest-priority intervention.
2. **Investigate Q2 drop-off** — Revenue fell ~17% in Q2, the steepest single-quarter decline; identifying the trigger could prevent recurrence.
3. **Targeted retention campaigns** — With dissatisfaction at 60% in Q4, loyalty programs and proactive customer outreach are needed to stabilize demand.
4. **Reassess discount strategy** — Average discounts are nearly uniform across all 16 credit card types (~0.58–0.64%), suggesting the current discount model is not driving differentiated purchasing behavior.

---

## SQL Techniques Demonstrated

- `JOIN` across multiple tables (customer, order, product)
- Subqueries and nested `SELECT` statements
- Aggregation: `COUNT`, `SUM`, `AVG`, `GROUP BY`
- Window functions: `LAG()`, `RANK() OVER (PARTITION BY ...)`
- Date arithmetic with `JULIANDAY()`
- Conditional aggregation with `CASE WHEN`
- Quarter-over-quarter percentage change calculation

---

## Files

| File | Description |
|---|---|
| `New_Wheels_SQL_Report.pdf` | Full project report with all queries, outputs, and insights |

---

## Business Questions Answered

1. Customer distribution across states
2. Top 5 preferred vehicle makers
3. Most preferred vehicle maker per state (with tie handling via `RANK()`)
4. Overall and quarterly average customer ratings
5. Quarterly feedback distribution and dissatisfaction trend
6. Quarterly order volume trend
7. Net revenue and quarter-over-quarter % change
8. Combined revenue and order trend analysis
9. Average discount by credit card type
10. Average shipping time by quarter

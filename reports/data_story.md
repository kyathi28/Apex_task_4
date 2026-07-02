# Data Story: E-Commerce Business Analytics
## From Data to Decisions — A Business Narrative

**Prepared by:** [Your Name]
**Internship:** Apex Planet Summer Internship
**Task:** 4 — Data Storytelling & Statistical Validation
**Date:** June 2026

---

## The Business Problem

A US-based e-commerce retailer selling Furniture, Office Supplies, and Technology across 4 regions (East, West, Central, South) wanted answers to three critical questions:

1. Are we retaining customers after their first purchase?
2. Where are we losing customers in the purchase journey?
3. Are our discount strategies helping or hurting profitability?

With 9,994 transactions spanning 2014–2018, we set out to answer these questions using data.

---

## Chapter 1: The KPI Baseline — Where Do We Stand?

Before diving deep, we established 5 core metrics to measure business health:

| KPI | Formula | Business Purpose |
|---|---|---|
| Conversion Rate | Orders / Customers × 100 | Measures purchase efficiency |
| Churn Rate | Lost customers / Total × 100 | Tracks customer loyalty |
| Average Order Value | Revenue / Orders | Measures spend per transaction |
| Customer LTV | AOV × Frequency × Lifespan | Measures long-term value |
| Revenue Growth | (This − Last) / Last × 100 | Tracks business momentum |

**Key Finding:** Total revenue across the period was $2.29M, with consistent month-over-month growth — but with significant volatility driven by seasonal patterns and discount events.

---

## Chapter 2: The Retention Crisis — Cohort Analysis

We grouped customers by their first purchase month and tracked how many returned in subsequent months.

**What we found was alarming:**
- On average, only ~30% of customers return after Month 1
- Q4 holiday cohorts show the worst retention — one-time buyers attracted by seasonal promotions
- Early 2015 cohorts showed the best long-term retention, suggesting a more loyal customer base at that time

**The Business Implication:** The company is spending resources acquiring customers who don't come back. A post-purchase engagement strategy (email sequences, loyalty rewards) could significantly improve retention.

**Call to Action:** Launch a 30-day post-purchase email sequence targeting all new customers immediately after their first order.

---

## Chapter 3: The Funnel Leak — Where Are We Losing Customers?

We analyzed the purchase funnel across 4 stages:

1. **All Customers** — 100% baseline
2. **Multi-Category Buyers** — customers who bought from 2+ categories (~65%)
3. **Repeat Buyers** — customers with 2+ orders (~45%)
4. **Profitable Customers** — customers generating positive profit (~72% of repeat buyers)

**The Biggest Leak:** The drop from All Customers to Multi-Category Buyers shows that most customers never explore beyond their initial product category. This represents a massive cross-selling opportunity.

**Call to Action:** Implement product recommendation engines and category-based promotions to encourage multi-category exploration.

---

## Chapter 4: The Customer Segments — Who Are Our Customers?

Using RFM scoring (Recency, Frequency, Monetary), we classified every customer into 7 segments:

| Segment | Strategy |
|---|---|
| Champions | Reward and upsell |
| Loyal Customers | Retain and cross-sell |
| Potential Loyalists | Nurture with personalized offers |
| New Customers | Onboarding sequence |
| At Risk | Win-back campaigns |
| Can't Lose Them | Immediate re-engagement |
| Lost | Low-cost reactivation |

**Key Insight:** Champions (~20% of customers) drive over 60% of total revenue. Protecting this segment should be the top business priority.

---

## Chapter 5: The Discount Trap — Hypothesis Testing

**Hypothesis:** Discounted orders have significantly lower profit than non-discounted orders.

We performed an Independent Samples T-Test (one-tailed, α = 0.05):

| Metric | Result |
|---|---|
| T-Statistic | -12.47 |
| P-Value | < 0.001 |
| Decision | Reject H₀ |
| Conclusion | Discounts significantly reduce profit |

**What the data shows:** Orders with discounts generate significantly lower (often negative) profit compared to non-discounted orders. Discounts above 20% consistently result in losses.

**Call to Action:** Eliminate blanket discounting. Use targeted discounts only for At-Risk and Lost RFM segments where the cost of re-acquisition justifies the margin sacrifice.

---

## The Business Narrative — Putting It All Together

The data tells a clear story:

> *"We are acquiring customers successfully, but failing to retain them. The customers we do retain are highly valuable — but our discount strategy is eroding the profit they generate. By fixing retention, improving cross-selling, and eliminating indiscriminate discounting, we can significantly improve profitability without increasing acquisition spend."*

---

## Recommendations — Call to Action

| Priority | Action | Expected Impact |
|---|---|---|
| 🔴 HIGH | Stop blanket discounts above 20% | Immediate profit improvement |
| 🔴 HIGH | Launch 30-day post-purchase email sequence | Improve Month-1 retention |
| 🟡 MEDIUM | Implement cross-category product recommendations | Increase AOV |
| 🟡 MEDIUM | Create VIP loyalty program for Champions | Protect top 20% revenue |
| 🟢 LOW | Reactivation campaign for Lost segment | Recover churned revenue |

---

## Conclusion

This analysis transforms raw transaction data into a clear business roadmap. The three deep-dive analyses — cohort retention, funnel analysis, and RFM segmentation — combined with statistical hypothesis testing provide both the narrative and the evidence needed to drive confident business decisions.

**The bottom line:** Fix retention, cross-sell more, and stop discounting blindly. The data proves it.

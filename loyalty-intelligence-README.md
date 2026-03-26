# Loyalty Intelligence — Customer Loyalty Strategy Hub

> A professional micro-site built to demonstrate customer loyalty strategy expertise: an educational homepage, an interactive scheme finder quiz, and sample dashboards for all 7 loyalty models.

[![Live Site](https://img.shields.io/badge/Live%20Site-GitHub%20Pages-c4694f?style=flat-square)](https://avratoglou-danai.github.io/loyalty-intelligence)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Danai%20Avratoglou-3d2314?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/danaiav/)

---

## What This Is

This project sits at the intersection of **customer analytics** and **loyalty programme strategy**. It was built as a portfolio piece and service demonstration — showing both analytical depth (the KPIs, models, and dashboards) and strategic thinking (which scheme fits which business, and why).

The site consists of three interconnected pages, each serving a distinct purpose.

---

## Pages

### `index.html` — Loyalty Intelligence Homepage

An editorial-style landing page that makes the case for loyalty programme investment:

- Why retention outperforms acquisition (with cited statistics)
- The five strategic reasons loyalty programmes matter
- An overview of all 7 loyalty scheme types
- A 3-step explanation of the full-service offering
- CTAs to the quiz and direct contact

### `loyalty-scheme-finder.html` — Loyalty Scheme Finder Quiz

A 9-question interactive quiz that recommends the best loyalty model for a given business. Questions cover:

1. Primary programme goal
2. Purchase frequency
3. Average transaction value
4. Available data
5. KPIs to improve
6. Customer base type
7. Willingness to pay for membership
8. Operational capacity
9. Desired emotional experience

**Output:** Weighted match score across 7 schemes, with pros & cons, a full KPI table (formula + what it measures + why it matters), an example structure (for hybrid), and runner-up recommendations.

**Closes with a CTA** to get in touch for a tailored analysis.

### `loyalty-dashboards.html` — Sample Dashboards (All 7 Schemes)

A tabbed dashboard with one panel per loyalty scheme, each showing the metrics that actually matter for that model:

| Scheme | Key Focus Areas |
|---|---|
| ⬡ Points & Redemption | Earned vs redeemed, reward tier popularity, cycle-over-cycle migration, redemption timing |
| ◈ Tier-Based Status | Tier pyramid, upgrade/downgrade velocity, benefit utilisation, retention by tier |
| ◎ Cashback | Incremental revenue vs cost, AOV uplift, purchase frequency, redemption by segment |
| ◇ Paid Loyalty | MRR growth, churn rate, payback period, benefit usage vs retention |
| ◉ Gamified | Enrolment vs active rate, challenge completion, streak distribution, engagement→purchase |
| △ Community | NPS trend, retention gap vs non-community, event ROI, engagement funnel |
| ⊕ Hybrid | Points layer + tier layer combined, CLV by tier × redemption, upgrade velocity |

All data is dummy/illustrative. Charts built with Chart.js.

---

## KPIs Tracked Across Dashboards

Each dashboard surfaces the metrics most relevant to its model. The full KPI library used:

| KPI | Formula |
|---|---|
| Retention Rate | (Customers end − New customers) ÷ Customers start |
| Repeat Purchase Rate | Customers with 2+ purchases ÷ Total customers |
| Purchase Frequency | Total purchases ÷ Total unique customers |
| Average Order Value | Total revenue ÷ Number of orders |
| Customer Lifetime Value | AOV × Purchase frequency × Avg customer lifespan |
| Redemption Rate | Rewards redeemed ÷ Rewards issued |
| Active Member Rate | Active members ÷ Total enrolled members |
| Incremental Revenue | Revenue from loyalty group − Revenue from control group |
| Loyalty ROI | (Incremental revenue − Programme costs) ÷ Programme costs |
| Tier Upgrade Rate | Members who moved up ÷ Total eligible members |
| Benefit Utilisation | Benefits used ÷ Total available benefits |
| Subscription Payback | Fee ÷ Monthly incremental benefit delivered |
| Community Engagement Rate | Active participants ÷ Total members |
| Challenge Completion Rate | Completed challenges ÷ Started challenges |
| Net Promoter Score | % Promoters − % Detractors |

---

## The 7 Loyalty Schemes

| Scheme | Best For | Core Mechanic |
|---|---|---|
| **Points & Redemption** | Mid-frequency, mid-AOV | Earn on every transaction, redeem freely |
| **Tier-Based Status** | Power-law customer base | Spend threshold → persistent status + privileges |
| **Cashback** | Price-sensitive, simple ops | % of spend returned as credit |
| **Paid Loyalty** | High-frequency, strong value prop | Fee-based membership with exclusive benefits |
| **Gamified** | High-frequency, digital-first, low AOV | Challenges, streaks, badges, leaderboards |
| **Community / Experiential** | Premium, lifestyle, purpose-led brands | Events, identity, belonging |
| **Hybrid** | Broad base with power-law top tier | Points (transactional) + Tiers (aspirational) |

---

## The Service

This site demonstrates the three-stage service offering:

1. **Data Analysis & Diagnosis** — RFM segmentation, cohort retention, LTV modelling, churn prediction applied to client data
2. **Scheme Design & Recommendation** — Custom structure: tiers, earn rates, reward catalogue, KPIs, 12-month roadmap
3. **Dashboard & Ongoing Tracking** — Custom performance dashboard delivered from day one

**Interested?** → [danai.avratoglou@gmail.com](mailto:danai.avratoglou@gmail.com)

---

## Tech Stack

- Pure HTML, CSS, JavaScript — no framework dependencies
- [Chart.js 4.4](https://www.chartjs.org/) — all dashboard charts
- [Google Fonts](https://fonts.google.com/) — Cormorant Garamond + Jost
- Hosted via GitHub Pages

---

## Related Portfolio Work

This site is part of a broader customer analytics portfolio. See also:

| Case Study | Focus | Tools |
|---|---|---|
| [LTV Analysis](../01-ltv-analysis/) | BG/NBD + Gamma-Gamma LTV modelling | Python, lifetimes |
| [CAC Analysis](../02-cac-analysis/) | CAC by channel, LTV:CAC ratio | Python, pandas |
| [Cohort Analysis](../03-cohort-analysis/) | Retention heatmap, churn patterns | Python, seaborn |
| [Loyalty Programme Design](../04-loyalty-program/) | Point-level segmentation, reward design | Python, pandas |
| [Hybrid Loyalty Model](../05-hybrid-loyalty-model/) | Tier + points evaluation | Python, seaborn |
| [Churn Prediction](../06-churn-prediction/) | Random Forest churn model | Python, scikit-learn |
| [Customer Segmentation](../07-customer-segmentation/) | RFM + K-Means clustering | Python, scikit-learn |
| [A/B Test Analysis](../08-ab-test-analysis/) | Statistical significance, business impact | Python, scipy |

---

*Built by [Danai Avratoglou](https://www.linkedin.com/in/danaiav/) · Customer Insights Analyst*

# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

**Student:** Bhoomi Solanki  
**Student ID:** 2511412  
**Repository:** `bhoomisolanki_2511412_part2_kpi_experiment`

---

## Business Context

A subscription-based digital product company launched a new **onboarding and activation campaign** to improve user conversion and early engagement. Users were split into:

- **Control Group (n = 693):** Existing onboarding experience
- **Treatment Group (n = 715):** New campaign experience

Leadership must decide whether to roll out the treatment to all users. This project frames the business problem, defines KPIs, analyses experiment results, evaluates guardrail metrics, and delivers a data-backed recommendation.

---

## Business Problem Statement

**Decision to make:** Should the new onboarding campaign be launched to all users?  
**Who is impacted:** All new users entering the product's onboarding funnel  
**What must improve:** Paid conversion rate (North Star Metric)  
**Risks to monitor:** Refund rate, support ticket load, revenue quality per converted user  
**Evidence required:** Statistical significance (p < 0.05) AND no material degradation in guardrail metrics

---

## Dataset Description

**File:** `data/campaign_experiment_data.xlsx`  
**Rows:** 1,408 users | **Columns:** 16

| Column | Description |
|---|---|
| user_id | Unique user identifier |
| signup_date | Date user signed up |
| experiment_group | Control or Treatment |
| region | North / South / East / West |
| device_type | Desktop / Mobile / Tablet |
| traffic_source | Email / Organic / Paid Search / Referral / Social |
| plan_type | Free / Basic / Premium |
| visited_landing_page | Binary (0/1) |
| started_trial | Binary (0/1) |
| completed_onboarding | Binary (0/1) |
| converted_to_paid | Binary (0/1) — **North Star Metric** |
| revenue_30d | Revenue generated in first 30 days |
| support_tickets_30d | Number of support tickets raised |
| refund_requested | Binary (0/1) |
| days_to_convert | Days from signup to conversion (NaN if not converted) |
| engagement_score | User engagement score (0–100) |

---

## North Star Metric

**Paid Conversion Rate** (`converted_to_paid`)

### Why Paid Conversion Rate?
1. It is the direct measure of the campaign's objective — turning trial/free users into paying customers
2. It connects directly to recurring subscription revenue and business growth
3. It sits at the bottom of the funnel — capturing the cumulative effect of all upstream campaign interventions
4. It is clear, binary, and measurable — making it ideal for statistical hypothesis testing

### Risk of Blind Optimisation
Optimising only for conversion rate without guardrails could attract low-quality users who convert but immediately refund, generate disproportionate support load, or subscribe to low-value plan tiers. The guardrail analysis addresses this risk.

---

## KPI Tree Summary

```
[NORTH STAR] Paid Conversion Rate
    │
    ├── [Acquisition Driver]
    │       ├── Landing Page Visit Rate
    │       └── Traffic Source Mix Quality
    │
    ├── [Activation Driver]
    │       ├── Trial Start Rate
    │       ├── Onboarding Completion Rate
    │       └── Avg Engagement Score
    │
    ├── [Revenue Driver]
    │       ├── Avg Revenue per User (ARPU)
    │       └── Days to Convert
    │
    └── [Guardrail Metrics]
            ├── Refund Rate
            ├── Support Ticket Rate
            ├── Revenue per Converted User
            ├── Segment-Level Decline Check
            └── Days to Convert (secondary positive signal)
```

Full KPI tree image: `outputs/kpi_tree.png`

---

## Data Quality & Preparation

Checks performed in `analysis/experiment_analysis.xlsx` → Sheet: "Data Quality":

| Check | Finding | Action |
|---|---|---|
| Duplicate user_ids | 8 duplicates found | Flagged; first occurrence retained |
| Missing device_type | 18 null values | Filled with "Unknown" |
| Missing traffic_source | 24 null values | Filled with "Unknown" |
| Missing engagement_score | 14 null values | Imputed with median (57.9) |
| Missing days_to_convert | 1,336 null values | Expected — non-converted users have no days value; retained as NaN |
| Invalid binary values | None found | No action required |
| Revenue outliers (>$1,000) | 24 records | Retained; flagged in notes (10 Control, 14 Treatment) |
| Revenue minimum | $0.00 (no negatives) | No action |
| Group balance | Control 693, Treatment 715 | Slight imbalance; acceptable for chi-square testing |

---

## Experiment Analysis Approach

All analysis performed in `analysis/experiment_analysis.xlsx` and `outputs/experiment_summary.xlsx`.

### Metrics Calculated per Group
- User count
- Landing page visit rate
- Trial start rate
- Onboarding completion rate
- Paid conversion rate (North Star)
- Average revenue per user (ARPU)
- Average revenue per converted user
- Refund rate
- Support ticket rate
- Average engagement score
- Average days to convert

### Segment Analyses (3 dimensions)
1. **By Region:** North, South, East, West
2. **By Device Type:** Mobile, Desktop, Tablet
3. **By Plan Type:** Free, Basic, Premium

---

## Hypothesis Test Summary

| Parameter | Value |
|---|---|
| Test Type | Chi-Square Test of Independence |
| Metric Tested | Paid Conversion Rate |
| H0 | Conversion rates are equal in both groups |
| H1 | Treatment has a higher conversion rate |
| Significance Level (α) | 0.05 |
| Chi-Square Statistic | 9.8024 |
| Degrees of Freedom | 1 |
| P-Value | 0.001743 |
| Decision | REJECT H0 (p < α) |
| Conclusion | Statistically significant improvement confirmed |

**Relative Lift in Conversion:** +120.3% (3.17% → 6.99%)

---

## Guardrail Metrics Considered

| Guardrail | Control | Treatment | Risk Level |
|---|---|---|---|
| Refund Rate | 0.00% | 0.42% | Moderate |
| Support Ticket Rate | 0.219/user | 0.372/user | High |
| Revenue per Converted User | $1,630 | $770 | Moderate |
| Days to Convert | 8.9 days | 6.4 days | Positive |
| Segment-Level Decline | — | None | Positive |

---

## Final Recommendation

**LAUNCH — Phased Rollout**

- **Phase 1:** Launch immediately to **Free-plan** and **Mobile** users (highest lift segments)
- **Phase 2:** Extend to remaining segments after 30 days of guardrail monitoring
- **Condition:** Resolve elevated support ticket rate and investigate revenue quality before full rollout
- **Defer:** Basic-plan segment shows only +5% lift — consider targeted messaging refinement

---

## Assumptions and Limitations

1. The 30-day observation window may not capture long-term retention or LTV differences
2. 8 duplicate user IDs were found; first occurrence was kept — results may be marginally affected
3. 18 missing device_type and 24 missing traffic_source values were imputed as "Unknown"
4. Revenue outliers (>$1,000) were retained — they may skew average revenue per converted user
5. The experiment assumes random assignment was executed correctly (no selection bias)
6. Chi-Square test assumes independence of observations — assumed valid for this experiment design

---

## Screenshots Included

| File | Description |
|---|---|
| `screenshots/summary_metrics.png` | Control vs Treatment full summary metrics table |
| `screenshots/hypothesis_test_output.png` | Chi-square test inputs, outputs, and bar chart |
| `screenshots/kpi_tree_preview.png` | KPI tree visual with drivers, sub-drivers, and guardrails |

---

## Repository Structure

```
bhoomisolanki_2511412_part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx        # Raw dataset
├── analysis/
│   ├── experiment_analysis.xlsx             # Cleaned data + hypothesis test workbook
│   └── hypothesis_test_notes.md             # Hypothesis framing and test interpretation
├── outputs/
│   ├── kpi_tree.png                         # KPI tree diagram
│   ├── experiment_summary.xlsx              # Summary metrics (overall + segment)
│   └── recommendation_memo.md              # Full decision recommendation
├── screenshots/
│   ├── summary_metrics.png                 # Summary table screenshot
│   ├── hypothesis_test_output.png          # Hypothesis test output screenshot
│   └── kpi_tree_preview.png               # KPI tree preview screenshot
└── README.md
```

---

*Submitted by Bhoomi Solanki | Student ID: 2511412 | Part 2: KPI Framework & Experiment Analysis*

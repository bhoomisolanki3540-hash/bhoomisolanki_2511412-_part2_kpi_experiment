# Recommendation Memo
## Campaign Experiment — Onboarding & Activation Campaign

**To:** Leadership / Product Decision Team  
**From:** Bhoomi Solanki (Student ID: 2511412), Business Analyst  
**Date:** June 2026  
**Subject:** A/B Experiment Recommendation — New Onboarding Campaign

---

## Executive Summary

The new onboarding and activation campaign shows a **statistically significant improvement** in paid conversion rate, increasing it from **3.17% (Control) to 6.99% (Treatment)** — a **120.3% relative lift** (p-value = 0.001743, well below the 0.05 threshold).

All funnel metrics improved. However, three guardrail risks were identified:
- Support ticket rate increased by ~70%
- Average revenue per converted user dropped by ~53%
- A small refund rate appeared in the Treatment group (0.42%)

**Final Recommendation: LAUNCH with phased rollout, prioritising Free-plan users, with active monitoring of guardrail metrics.**

---

## 1. Business Problem Statement

The company runs a subscription-based digital product and launched a new onboarding and activation campaign. The core decision is:

**Should the new campaign experience be rolled out to all users?**

- **Who is impacted:** All new users entering the onboarding funnel
- **What must improve:** Paid conversion rate (North Star Metric)
- **Risks to monitor:** Refund rate, support ticket load, revenue quality per converted user
- **Evidence required:** Statistical significance (p < 0.05), no meaningful degradation in guardrail metrics

---

## 2. North Star Metric

**North Star Metric: Paid Conversion Rate**  
*(Number of users who convert to a paid plan / Total users in experiment)*

### Why This Is the North Star
- It is the most direct measure of campaign success: users moving from free/trial to revenue-generating subscriptions
- It connects directly to business growth — higher conversion = more recurring revenue
- It sits at the bottom of the funnel, capturing whether ALL upstream improvements (landing page visits, trial starts, onboarding completions) are translating into business value

### Why Other Metrics Are Supporting, Not North Star
- **Landing page visit rate** — top-of-funnel; does not guarantee downstream conversion
- **Trial start rate** — mid-funnel; users can start trials and never convert
- **Engagement score** — a behavioural signal, not a revenue signal
- **ARPU** — can be misleading if conversion volume is low

### Risk of Blind Optimisation
If conversion rate is optimised in isolation, the campaign could attract low-quality users who convert but immediately refund, generate high support load, or generate lower subscription revenue per user. This is exactly what the guardrail analysis reveals in the Treatment group.

---

## 3. KPI Tree Summary

```
[North Star] Paid Conversion Rate
    │
    ├── [Acquisition Driver] Traffic & Landing Page
    │       ├── Landing Page Visit Rate (63.6% → 72.6%)
    │       └── Traffic Source Mix (Organic / Paid / Social / Referral)
    │
    ├── [Activation Driver] Onboarding & Engagement
    │       ├── Trial Start Rate (25.1% → 29.1%)
    │       ├── Onboarding Completion Rate (15.6% → 21.3%)
    │       └── Avg Engagement Score (57.0 → 62.9)
    │
    ├── [Revenue Driver] Monetisation Quality
    │       ├── Avg Revenue per User (ARPU: $51.75 → $53.88)
    │       └── Days to Convert (8.9 → 6.4 days)
    │
    └── [Guardrail Metrics]
            ├── Refund Rate (0.00% → 0.42%) [CAUTION]
            ├── Support Ticket Rate (0.219 → 0.372) [HIGH RISK]
            ├── Revenue per Converted User ($1,630 → $770) [CAUTION]
            ├── Days to Convert (POSITIVE — faster)
            └── Segment-Level Decline (None — POSITIVE)
```

---

## 4. Experiment Result Summary

| Metric | Control | Treatment | Change |
|---|---|---|---|
| User Count | 693 | 715 | +22 |
| Landing Page Visit Rate | 63.6% | 72.6% | +9.0 pp |
| Trial Start Rate | 25.1% | 29.1% | +4.0 pp |
| Onboarding Completion | 15.6% | 21.3% | +5.7 pp |
| **Paid Conversion Rate** | **3.17%** | **6.99%** | **+3.82 pp / +120.3%** |
| ARPU | $51.75 | $53.88 | +$2.13 |
| Rev per Converted User | $1,630 | $770 | -$860 |
| Refund Rate | 0.00% | 0.42% | +0.42 pp |
| Avg Support Tickets | 0.219 | 0.372 | +0.153 |
| Avg Engagement Score | 57.0 | 62.9 | +5.9 |
| Avg Days to Convert | 8.9 | 6.4 | -2.5 days |

---

## 5. Hypothesis Test Interpretation

- **Test:** Chi-Square Test of Independence
- **H0:** Conversion rates are equal across groups
- **H1:** Treatment has a higher conversion rate
- **Chi-Square Statistic:** 9.8024
- **P-Value:** 0.001743
- **Decision:** p < α (0.05) → **REJECT H0**

The result is **statistically significant**. There is a 99.8% confidence that the observed conversion lift is real and not due to random chance.

---

## 6. Guardrail Metric Analysis

### Refund Rate
- Control: 0.00% | Treatment: 0.42%
- **Risk Level: Moderate.** Treatment attracted 3 refund requests vs. 0 in Control. While small, this must be monitored at scale — if the refund rate holds at 0.42%, it creates customer dissatisfaction and revenue leakage.

### Support Ticket Rate
- Control: 0.219 avg tickets/user | Treatment: 0.372 avg tickets/user
- **Risk Level: High.** Support load increased ~70%. This suggests the new onboarding may be introducing confusion or unmet expectations. At full scale, this significantly increases operational cost and could harm customer satisfaction.

### Revenue per Converted User
- Control: $1,630 | Treatment: $770
- **Risk Level: Moderate.** The Treatment converts more users, but each converted user generates 53% less revenue. This may indicate Treatment attracts Free-plan users who convert at lower plan tiers. Volume gain must outweigh the unit revenue loss.

### Days to Convert
- Control: 8.9 days | Treatment: 6.4 days
- **Risk Level: Low / Positive.** Faster conversion is a healthy signal — users are reaching the decision point faster, which reduces churn risk during the trial period.

### Segment-Level Decline
- No region, device, or plan segment showed a decline in conversion rate.
- **Risk Level: None.** The campaign is broadly effective.

---

## 7. Segment-Level Insights

| Segment | Control Conv% | Treatment Conv% | Lift |
|---|---|---|---|
| North | 3.4% | 8.9% | +162% |
| South | 3.3% | 7.6% | +130% |
| East | 2.5% | 6.4% | +156% |
| West | 3.4% | 5.0% | +47% |
| Mobile | 2.6% | 7.3% | +181% |
| Desktop | 4.5% | 6.5% | +44% |
| Tablet | 1.8% | 7.1% | +294% |
| Free plan | 3.0% | 9.2% | +206% |
| Basic plan | 3.6% | 3.8% | +5% |
| Premium plan | 2.8% | 6.2% | +121% |

**Key Insight:** The campaign is most impactful for Free-plan users (+206%), Mobile users (+181%), and North region (+162%). The Basic plan segment shows the lowest lift (+5%) — the campaign's messaging may be less differentiated for that segment.

---

## 8. Final Recommendation

### Decision: LAUNCH — Phased Rollout

**Rationale:**
1. The primary metric (paid conversion) shows a statistically significant 120.3% improvement (p = 0.001743).
2. All funnel stages improved — the campaign creates end-to-end positive impact.
3. No segment declined — the treatment is broadly safe.
4. ARPU improved slightly at the aggregate level.

**Phased Launch Conditions:**
- **Phase 1:** Roll out immediately to **Free-plan users** (highest lift segment, +206%) and **Mobile users** (second highest, +181%).
- **Phase 2:** After 30 days of monitoring, extend to remaining segments if guardrail metrics stabilise.
- **Do not launch broadly to Basic plan users** until the low lift (+5%) is investigated — the messaging may need to be adapted.

**Before Full Rollout, Must Resolve:**
- Reduce support ticket rate — invest in clarifying onboarding content to reduce user confusion
- Investigate revenue per converted user — determine whether Treatment users are selecting lower-value plan tiers and why

---

## 9. Risks and Limitations

1. **Revenue Quality Risk:** If the 53% drop in revenue per converted user holds at scale, total revenue could be net-neutral despite higher conversion volume. Further analysis using LTV (Lifetime Value) data would clarify this.
2. **Support Cost Risk:** A 70% increase in support ticket rate at scale significantly increases operational burden. This must be resolved before full launch.
3. **Short Experiment Window:** The experiment captures only 30-day revenue. Long-term retention and churn behaviour of Treatment users are unknown.
4. **Imbalanced Groups:** Control (693) and Treatment (715) are not perfectly balanced, though the difference is small and should not meaningfully bias results.
5. **Missing Data:** 18 device_type values and 24 traffic_source values were missing. These were imputed as "Unknown" for analysis but may introduce small biases in segment reporting.
6. **Outliers:** 24 users with revenue > $1,000 (mostly in Control) may be inflating the control's avg revenue per converted user. Outlier impact should be investigated.

---

## 10. Next Steps

1. **Immediate:** Begin Phase 1 rollout to Free-plan + Mobile segments
2. **Week 1–2:** Audit onboarding content to identify sources of support ticket volume
3. **Week 2–4:** Track 60-day revenue per cohort to validate LTV comparison
4. **Month 2:** Evaluate Basic-plan messaging separately; consider a targeted A/B test for that segment
5. **Month 2:** Full rollout decision based on guardrail metric review
6. **Ongoing:** Set up automated dashboards to monitor conversion rate, support ticket rate, and refund rate by segment weekly

---

*Submitted by Bhoomi Solanki | Student ID: 2511412 | Part 2: KPI Framework & Experiment Analysis*

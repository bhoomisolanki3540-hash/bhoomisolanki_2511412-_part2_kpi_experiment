# Hypothesis Test Notes
## Campaign Experiment — Onboarding & Activation Campaign

**Student:** Bhoomi Solanki | **Student ID:** 2511412  
**Date:** June 2026

---

## 1. Business Context

The company ran an A/B experiment to evaluate a new onboarding and activation campaign. Users were split into:
- **Control Group (n = 693):** Existing onboarding experience
- **Treatment Group (n = 715):** New campaign experience

Leadership must decide whether to roll out the treatment to all users based on statistically sound evidence.

---

## 2. Hypothesis Framing

### Null Hypothesis (H0)
> The paid conversion rate for the Treatment group is **equal to** the paid conversion rate for the Control group.  
> H0: p_treatment = p_control

### Alternate Hypothesis (H1)
> The paid conversion rate for the Treatment group is **higher than** the paid conversion rate for the Control group.  
> H1: p_treatment > p_control

### Test Direction
- **One-tailed test** (directional): We are specifically testing whether the Treatment is *better*, not just *different*.
- The Chi-Square test is inherently two-tailed, but given the business direction (we only care if Treatment improves conversion), the p-value is interpreted in a one-tailed context.

---

## 3. Metric Selected

**Primary Metric:** Paid Conversion Rate (`converted_to_paid`)

### Reason for Choosing This Metric
1. **North Star Alignment:** Paid conversion rate is the North Star metric — it directly measures whether users move from free/trial experience to revenue-generating paid subscriptions.
2. **Business Decision Relevance:** The campaign's explicit goal is to improve conversion. This is the clearest, most direct measure of campaign success.
3. **Binary & Measurable:** The metric is a binary outcome (0 or 1), making it well-suited for proportion-based hypothesis tests.
4. **Revenue Impact:** Every additional converted user directly contributes to subscription revenue, the core business model.

---

## 4. Test Parameters

| Parameter | Value |
|---|---|
| Test Type | Chi-Square Test of Independence |
| Significance Level (α) | 0.05 |
| Test Direction | One-tailed (directional) |
| Metric Tested | Paid Conversion Rate |
| Tool Used | Python (scipy.stats.chi2_contingency) |

---

## 5. Test Inputs

### Contingency Table

| Group | Converted | Not Converted | Total |
|---|---|---|---|
| Control | 22 | 671 | 693 |
| Treatment | 50 | 665 | 715 |

### Conversion Rates
- **Control:** 22 / 693 = **3.17%**
- **Treatment:** 50 / 715 = **6.99%**
- **Absolute Difference:** +3.82 percentage points
- **Relative Lift:** +120.3%

---

## 6. Test Output

| Output | Value |
|---|---|
| Chi-Square Statistic (χ²) | **9.8024** |
| Degrees of Freedom | **1** |
| P-Value | **0.001743** |
| Alpha (α) | 0.05 |

---

## 7. Interpretation Logic & Decision

### Decision Rule
> Reject H0 if p-value < α (0.05)

### Result
> p-value = **0.001743** < **0.05** → **REJECT the Null Hypothesis**

### Statistical Conclusion
There is **statistically significant evidence** at the 5% significance level that the Treatment group has a **higher paid conversion rate** than the Control group.

The probability of observing this large a difference (or larger) by random chance alone, if H0 were true, is only **0.17%** — well below the 5% threshold.

---

## 8. Business Interpretation

| Aspect | Interpretation |
|---|---|
| Primary Signal | Treatment campaign significantly improves paid conversion (3.17% → 6.99%) |
| Magnitude | 120.3% relative improvement — a substantial, practically meaningful lift |
| Statistical Confidence | 99.8% confidence the observed difference is real (not due to chance) |
| Revenue Impact | If extended to all users, ~3.82% more users convert to paid subscriptions |
| Funnel Impact | Treatment improves every stage: LP visit rate, trial start, onboarding completion, and final conversion |

---

## 9. Guardrail Metric Considerations

While the primary test result strongly supports the Treatment, the following guardrail signals must be weighed:

| Guardrail | Control | Treatment | Signal |
|---|---|---|---|
| Refund Rate | 0.00% | 0.42% | Caution — Monitor |
| Support Ticket Rate | 0.219/user | 0.372/user | Risk — Up 70% |
| Rev per Converted User | $1,630 | $770 | Revenue Quality Risk |
| Days to Convert | 8.9 days | 6.4 days | Positive |
| Segment Decline | — | None | Positive |

**Conclusion:** The primary hypothesis test strongly supports launching, but support ticket volume and revenue per converted user must be investigated before a full rollout.

---

## 10. Next Steps

1. Validate the statistical test result with a two-proportion z-test as a secondary confirmation.
2. Investigate the elevated support ticket rate — is onboarding content confusing?
3. Analyze revenue quality — are Treatment converters skewing toward lower-value plan tiers?
4. Consider a phased rollout, starting with the Free plan segment where lift was highest (+206%).

# Project Walkthrough: RQ1 to RQ4

The whole project as one story, in the order it was done. Each stage links to its detailed report in the main repository.

```
Raw data audit → RQ1 acceptance → RQ2 default drivers → RQ2 models → RQ3 safest portfolio → RQ4 most profitable portfolio
```

---

## Stage 0: Data audit

**Goal:** understand the data before touching it. Nothing was deleted or imputed at this stage.

Findings:
- 33 junk rows in the accepted file (embedded summary lines such as "Total amount funded in policy code 2…").
- `member_id` was 100% empty, and the loan description was 94% empty.
- Suspicious values were flagged, not deleted: DTI of −1 or 999, income of $0 or $110 million, revolving utilisation up to 892%.
- The rejected file had 157,954 exact duplicates. They were kept, because two different people can have identical basic fields.
- **"Accepted" ≠ repaid and "rejected" ≠ defaulted.** Rejected applicants have no outcome at all.

📄 [Initial audit report](https://github.com/Harsh54pro/All-Lending-Club/blob/main/reports/lending_club_initial_audit.md)

---

## Stage 1 (RQ1): What did Lending Club's approval rules look like?

**Approach:** compare accepted vs rejected applications over time, then fit a weighted logistic regression of *acceptance*.

![Acceptance over time](https://raw.githubusercontent.com/Harsh54pro/All-Lending-Club/main/results/figures/01_rq1_underwriting/fig01_cell04_accepted_vs_rejected_records__historical_acceptance_share.png)

**What we found:**
- **Credit floor:** the lowest FICO among approved loans was 662 (range 660–664) **every year from 2009 to 2018**. That is a strong sign of a minimum-score rule.
- **Product limits:** the maximum loan rose from $25k to $35k (2011) to $40k (2016).
- **Affordability ceilings:** the maximum DTI ended in .99 at ~25%, 30%, 35% and 40% in different years, consistent with stepwise DTI caps.
- **Acceptance share** peaked at 15% in 2013 and fell to 5% in 2018, as rejections grew 12.5× and approvals only 3.7× (2013→2018).
- **Inverted-U in loan size:** both very small and very large requests were less likely to be accepted.
- **Employment length** looked like the strongest signal (AUC 0.94 with it, 0.74 without), but 83% of rejected records say "<1 year", which suggests a *recording difference* between the two files. We flagged it rather than trusting it.

**Honest conclusion:** we can describe the *patterns* of approval (product limits, a credit floor, affordability screening), but we can't claim to have recovered Lending Club's actual algorithm.

📄 [Underwriting findings](https://github.com/Harsh54pro/All-Lending-Club/blob/main/reports/lending_club_underwriting_findings.md) · [RQ1 final](https://github.com/Harsh54pro/All-Lending-Club/blob/main/reports/lending_club_rq1_final.md)

---

## Stage 2 (RQ2a): What separates defaulters from good borrowers?

**Approach:** define the target, handle censoring, audit leakage, then study each feature.

- Target: Charged Off/Default = 1, Fully Paid = 0, still-running loans excluded.
- Only **mature cohorts** kept → 676,302 loans, 14.87% default.
- 60-month loans default far more (25.2% vs 14.0%).

![Default by band](https://raw.githubusercontent.com/Harsh54pro/All-Lending-Club/main/results/figures/02_rq2_exploratory/fig09_cell23_default_rate_by_feature_band.png)

| Factor | Lowest-risk group | Highest-risk group |
|---|---|---|
| FICO | 800+: 4.0% | 660–670: 19.9% |
| Income | $250k+: 10.0% | <$25k: 21.4% |
| DTI | 0–5: 11.2% | 35–40: 22.6% |
| Utilisation | 0–10%: 10.9% | 100%+: 19.9% |
| Inquiries (6 months) | 0: 12.8% | 6+: 28.1% |
| Loan amount | all bands 14–17%, roughly flat | |

**Economic reading:** *relative* burden (debt vs income) matters more than the absolute loan size.

Then came feature engineering (FICO midpoint, log income, loan-to-income, payment-to-income, ...), WOE/IV, correlation and VIF, which led to a lean regression specification.

📄 [RQ2 exploratory findings](https://github.com/Harsh54pro/All-Lending-Club/blob/main/reports/lending_club_rq2_exploratory_findings.md)

---

## Stage 3 (RQ2b): Can we predict default better than Lending Club's grade?

**Approach:** chronological split (train 2007–13, validate 2014, test 2015), logistic baselines, then LightGBM/XGBoost on three information sets, followed by ablation, tuning, SHAP, stability checks and calibration.

| 2015 test | AUC |
|---|---:|
| Contract-aware LightGBM | **0.686** |
| Borrower + sub-grade | 0.684 |
| Lending Club sub-grade | 0.678 |
| Borrower-only LightGBM | 0.665 |
| Logistic regression | 0.653 |

**Takeaways:**
- ML > regression on the same information.
- Combining our model with Lending Club's grade > either alone.
- Borrower-only ML did **not** beat Lending Club's grade. The grade carries information we don't have.
- Calibrated models still **underpredicted** 2015 defaults by about 1.4–1.9 points, so the later stages stress-test PD.

📄 [RQ2 machine learning final](https://github.com/Harsh54pro/All-Lending-Club/blob/main/reports/lending_club_rq2_machine_learning_final.md)

---

## Stage 4 (RQ3): Pick the safest loans under constraints

- **Same volume (80%)**: the contract-aware model chose **567 fewer defaults** than the sub-grade (95% CI 381–752; significant after Holm correction).
- **Same capital**: minimising default *count* favours big loans, while minimising defaulted *dollars* spreads money across smaller loans ($36M less defaulted principal).
- **Risk appetite 10%**: every model breached it without a buffer; a 20% PD stress fixed it, at a cost in volume.

📄 [RQ3 final](https://github.com/Harsh54pro/All-Lending-Club/blob/main/reports/lending_club_rq3_final.md) · Wiki: [Portfolio Selection](Portfolio-Selection-and-Risk-Appetite)

---

## Stage 5 (RQ4): Pick the most profitable loans

- Cash flows were reconstructed, the accounting checked, LGD ≈ 90% of exposure measured, and discounting applied at 5%.
- Accept-all 2015: **−$7.9M** NPV. Positive-expected-profit policy: **+$7.9M**. Risk ranking at the same count: **+$14.8M**.
- The profit model was **$65M too optimistic**, roughly half from PD error and half from payoff error.
- Profit ranking wins when capital is scarce; risk ranking wins at moderate-to-high volume. A PD stress or joint risk–profit constraints get close to the best result (~$14M).
- Across 12 financial scenarios, both smart policies beat accept-all every time; neither dominates the other.

![Capital-profit frontier](https://raw.githubusercontent.com/Harsh54pro/All-Lending-Club/main/results/figures/05_rq4_profit/fig30_cell57_capital_profit_frontier.png)

📄 [RQ4 final](https://github.com/Harsh54pro/All-Lending-Club/blob/main/reports/lending_club_rq4_final.md) · Wiki: [Loan Economics](Loan-Economics-Profit-and-NPV)

---

## What this project does *not* claim

- Nothing about how **rejected** applicants would have behaved (no reject inference).
- No **causal** effects: everything is association.
- The dollar figures are **reconstructed approximations** under stated assumptions, not audited profits.
- 2015 was used for evaluation after some exploration, so the best grid points need a fresh vintage to confirm.

---

Back to [Home](Home) · Next: [Interview Q&A →](Interview-Questions-and-Answers)

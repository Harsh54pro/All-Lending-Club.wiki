# Data Traps: Leakage, Censoring and Selection Bias

Most credit-risk projects found online make at least one of these mistakes. Knowing them, and showing how you avoided them, is what separates a careful analyst from someone who only ran `model.fit()`.

---

## Trap 1: Target leakage (using the future to predict the future)

**What it is:** A feature contains information that would only exist *after* the decision you're trying to make.

**Example from this data:** `last_pymnt_d` (date of last payment) is missing for 526 loans, and **all 526 defaulted**. A model would learn "missing last payment date → default" and look brilliant, but at application time no payment has happened yet, so the feature cannot exist.

Other leaky columns: `total_pymnt`, `recoveries`, `out_prncp`, updated FICO scores, hardship and settlement fields.

**A sneakier example:** `policy_code` perfectly separates accepted from rejected records. An acceptance model with it scores ~100%, but it is a bookkeeping code, not a borrower characteristic.

**How we avoided it:** Every column was put in one of three time buckets: application, contract, or after issuance (see [Dataset and Features](Dataset-and-Features-Explained)). Only the first two were allowed as predictors.

> 💡 Rule of thumb: if a feature's Information Value is above 0.5, or a model's AUC is suspiciously close to 1, check for leakage before celebrating.

---

## Trap 2: Right-censoring (judging a story before it ends)

**What it is:** Many loans are still running ("Current") when the data was collected (about March–April 2019). Their final outcome is unknown.

**Wrong fix #1: call them "good".** A 2018 loan that is current after 4 months may still default in year 2 or 3. That makes recent loans look far safer than they are.

**Wrong fix #2: drop them and keep only finished loans.** This sounds safe but is subtly biased. Early in a loan's life, the loans that have *finished* are mostly the ones that **defaulted early** or **prepaid early**. Imagine 100 loans from 2018: 10 defaulted early, 10 prepaid, 80 are still current. Keeping only the 20 finished loans gives a 50% default rate, which is nonsense.

**How we avoided it:** Use only **mature vintages**, where almost everything has finished:

| Term | Vintages kept | Outcome coverage |
|---|---|---|
| 36 months | issued 2007–2015 | 99.98% |
| 60 months | issued 2010–2013 | 99.98% |

For example, only 12% of 2018's 36-month loans had a final outcome. Using them would have been misleading.

---

## Trap 3: Selection bias (you only see the outcomes of people you approved)

**What it is:** Lending Club rejected about 92% of applications. Those applicants never received a loan, so their repayment behaviour is unknown. Our default models learn only from people who **passed** Lending Club's screening.

**Consequences:**
- A model trained on approved borrowers can't be trusted on applicants Lending Club would have declined (e.g., FICO below 660). It has barely seen any.
- Some features look weak only *because* of screening. Bankruptcies, for example, barely matter in our models, partly because most people with bad records were already rejected.

**How we handled it:** We made no claims about rejected applicants. RQ3 and RQ4 are described as a **second-stage screen** on top of Lending Club's approvals. The standard fix, *reject inference*, needs strong assumptions and was deliberately left out.

---

## Trap 4: Random train/test splits on time-ordered data

**What it is:** Shuffling all loans and splitting 80/20 lets the model learn from 2015 loans and then be "tested" on 2012 loans. Real lenders always predict the *future*, and the economy and the lending rules change over time.

**How we avoided it:** A **chronological (out-of-time)** split:

| Train | Validation | Test |
|---|---|---|
| 2007–2013 | 2014 | 2015 |

The models were tuned only on 2014. 2015 was used once, at the end.

**Honest caveat:** In real life, 2014 loans wouldn't all have *finished* by early 2015, so this is a retrospective simulation, not an exact point-in-time replay. We also looked at 2015 during early exploration, which the reports say openly.

---

## Trap 5: The accuracy paradox (class imbalance)

85% of mature loans were repaid. A "model" that says **nobody will default** is 85% accurate and completely useless.

**How we avoided it:** No accuracy metric. We used ranking metrics (AUC, Gini, KS, AP), probability metrics (Brier, log loss, calibration curves) and, in the end, **dollar metrics** (NPV), which are what a lender actually cares about.

We also did **not** use SMOTE or class weights. Rebalancing distorts the predicted probabilities, and RQ3/RQ4 need probabilities that are correct in absolute terms.

---

## Trap 6: Misreading missing values

`mths_since_last_delinq` is missing for 52% of loans. That usually means **the borrower never had a delinquency**, not "unknown". Filling it with 0 would say "they were delinquent 0 months ago", which is the opposite of the truth.

**How we handled it:** Kept missing values as missing. Tree models (LightGBM) learn which way to send them, and missing categories were kept as their own level.

---

## Trap 7: Confusing correlation with causation

Defaulters paid higher interest rates. Did the high rate *cause* the default? Partly maybe (a bigger payment burden), but mostly Lending Club **charged them more because it already thought they were risky**. The rate is *endogenous*.

**How we handled it:** All results are described as **associations**, never "X causes default". SHAP explains the *model*, not the real world.

---

## Trap 8: Treating "default" as the same as "loss" and "repaid" as the same as "profit"

From RQ4:
- **4.7% of defaulted 2015 loans still had non-negative NPV**, because enough was repaid before they stopped.
- **3.6% of fully repaid loans had negative NPV**, often low-rate loans that were prepaid quickly, so too little interest was earned to cover costs.

That is why RQ4 models money, not just default/no default.

---

Back to [Home](Home) · Next: [Models and Metrics →](Models-and-Metrics-Explained)

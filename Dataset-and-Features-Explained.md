# Dataset and Features Explained

This page covers what is in the data, what every column used in the project means, **when** that information becomes known (which decides whether a model may use it), and how the engineered features are built.

---

## 1. The two files

| File | Rows | Columns | What one row is |
|---|---:|---:|---|
| **Accepted** (`accepted_2007_to_2018Q4`) | 2,260,701 | 151 | A loan that Lending Club **issued**, with its full repayment history |
| **Rejected** (`rejected_2007_to_2018Q4`) | 27,648,741 | 9 | An application that was **declined**. It has only 9 basic fields and **no repayment outcome** (the money was never lent) |

Important consequences:

- Only accepted loans can teach us about **default**. Rejected applicants never got a loan, so we can't know whether they would have repaid.
- The rejected file shares only a few columns with the accepted file, so RQ1 (accept vs reject) can only use those few: amount, DTI, employment length, date and state.
- Raw CSVs were converted once to **Parquet**, a compressed columnar format. It loads much faster and can read just the columns you need.

---

## 2. When is each piece of information known?

This is the single most important idea for avoiding cheating (leakage). Every column falls into one of three time buckets:

```
 Application time              Decision / contract time          After the loan is issued
 (borrower + credit bureau)    (Lending Club's decision)         (outcomes, FUTURE information)
 ───────────────────────────   ─────────────────────────────     ────────────────────────────────
 income, DTI, FICO,            grade, sub_grade, int_rate,       total_pymnt, recoveries,
 inquiries, utilisation,       installment, funded_amnt          last_pymnt_d, loan_status,
 employment, purpose ...                                         out_prncp, settlement, hardship
      ✅ OK for any model         ⚠️ only for "contract-aware"       ❌ NEVER as predictors
                                    models used after pricing        (only to measure results)
```

---

## 3. Borrower features (application time)

| Column | Plain meaning | Why a lender cares | What the data showed |
|---|---|---|---|
| `annual_inc` | Self-reported yearly income | Capacity to repay | PD falls from **21.4%** (<$25k) to **10.0%** ($250k+) |
| `dti` | Debt payments ÷ income × 100 (excluding the new loan) | How stretched the borrower already is | PD rises from **11.2%** (0–5) to **22.6%** (35–40) |
| `emp_length` | Years at current job (<1 to 10+) | Job stability | Missing → PD 20.9% vs 14.5% when present |
| `home_ownership` | RENT / MORTGAGE / OWN | Stability, some assets | Moderate SHAP importance |
| `verification_status` | Did Lending Club verify income? | Reliability of income figure | Its mix shifted over time (CSI 0.125) |
| `purpose` | Debt consolidation, credit card, small business… | Some purposes are riskier | 5th most important feature (SHAP) |
| `fico_range_low/high` | Credit score range at application | Past repayment behaviour | PD falls from **19.9%** (660–670) to **4.0%** (800+) |
| `inq_last_6mths` | Hard credit checks in the last 6 months | Hunger for credit / financial stress | PD rises from **12.8%** (0) to **28.1%** (6+) |
| `revol_util` | Credit-card balance ÷ credit limit | Spare borrowing room | PD rises from **10.9%** (0–10%) to **19.9%** (100%+) |
| `revol_bal` | Total revolving balance ($) | Size of card debt | Used through `revol_balance_to_income` |
| `open_acc` / `total_acc` | Open credit lines / all lines ever | Credit experience and activity | Small effects |
| `delinq_2yrs` | 30+ days-late events in 2 years | Recent repayment trouble | Weak here (approved borrowers were already screened) |
| `pub_rec`, `pub_rec_bankruptcies` | Bankruptcies, judgments, liens | Serious past distress | Weak (screened) |
| `mths_since_last_delinq` / `_record` | Months since last late payment / public record | How recent the trouble was | Mostly **missing = never happened** |
| `earliest_cr_line` | Date of first credit account | Length of credit history | Turned into `credit_history_years` |
| `loan_amnt` | Amount requested | Exposure size | **Almost no effect** on default rate by itself (~14–17% in every band) |
| `term` | 36 or 60 months | Longer exposure | 60-month PD **25.2%** vs 36-month **14.0%** |

## 4. Lending Club's decision fields (contract time)

| Column | Meaning | Caveat |
|---|---|---|
| `grade` / `sub_grade` | Lending Club's risk rating (A1 = safest … G5) | It *is* Lending Club's own model output. Using it means "standing on Lending Club's shoulders" |
| `int_rate` | Interest rate charged | Set **because of** the risk estimate (endogenous). Strongest single separator (SMD 0.58) |
| `installment` | Monthly payment | Depends exactly on amount, rate and term |
| `funded_amnt` | Amount actually lent | Used as the capital outlay in RQ4 |

## 5. Outcome fields (after issuance: never predictors)

| Column | Meaning | How it was used |
|---|---|---|
| `loan_status` | Final status | Builds the **target** |
| `total_pymnt` | All money received (includes recoveries) | Profit reconstruction (RQ4) |
| `total_rec_prncp` / `total_rec_int` / `total_rec_late_fee` | Principal / interest / late fees received | Exposure and NPV |
| `recoveries` / `collection_recovery_fee` | Money recovered after charge-off / fee paid to collectors | Loss given default |
| `last_pymnt_d` | Date of last payment | Timing of cash flows. A leakage example: it is missing **only** for defaulters |
| `issue_d` | Month the loan was issued | Vintage, train/test split |

## 6. The rejected file's 9 columns

`Amount Requested`, `Application Date`, `Loan Title`, `Risk_Score`, `Debt-To-Income Ratio`, `Zip Code`, `State`, `Employment Length`, `Policy Code`.

Traps found:
- `Risk_Score` is missing for **67%** of rows and ranges 0–990, so it is not comparable to FICO. Not used.
- `Policy Code` perfectly separates accepted from rejected records, which is leakage. Not used.
- `Employment Length = "< 1 year"` for **83%** of rejected rows (vs 8% of accepted). That looks like a recording artifact, not a real rule.
- DTI is stored as text like `"18.5%"`, and about 1.2 million rows have negative DTI (probably a code for "unknown").

---

## 7. Building the target: who counts as a "defaulter"?

| `loan_status` | Label |
|---|---|
| Fully Paid; *Does not meet the credit policy. Status: Fully Paid* | **0** (good) |
| Charged Off; Default; *Does not meet the credit policy. Status: Charged Off* | **1** (bad) |
| Current, In Grace Period, Late (16–30), Late (31–120) | **unknown**, so excluded (still running) |

Then we keep only **mature** loans (36-month loans issued up to 2015, 60-month up to 2013), where 99.98% of outcomes are known. This avoids the censoring trap explained in [Data Traps](Data-Traps-Leakage-Censoring-and-Selection-Bias).

Result: **676,302 loans, 14.87% default rate.** The models use the 621,022 mature **36-month** loans.

---

## 8. Engineered features, with worked examples

Suppose a borrower has: FICO range 690–694, income $60,000, a loan of $15,000 at 12% for 36 months (installment $498.21), DTI 18%, revolving balance $9,000, 8 open of 20 total accounts, first credit line in March 2005, and a loan issued in March 2015.

| Feature | Formula | Example | Why it helps |
|---|---|---|---|
| `fico` | (low + high) / 2 | (690 + 694) / 2 = **692** | One score instead of two near-identical columns |
| `log_income` | ln(annual income) | ln(60,000) = **11.00** | Going from $20k to $40k matters more than $200k to $220k. The log captures those diminishing returns |
| `loan_to_income` | loan ÷ income | 15,000 / 60,000 = **0.25** | Debt size *relative* to earning power |
| `payment_to_income` | 12 × installment ÷ income | 12 × 498.21 / 60,000 = **0.10** | Share of income the new loan's payments take (contract-aware) |
| `combined_debt_burden` | DTI/100 + payment-to-income | 0.18 + 0.10 = **0.28** | Approximate total burden including the new loan |
| `revol_balance_to_income` | revolving balance ÷ income | 9,000 / 60,000 = **0.15** | Card debt relative to income |
| `credit_history_years` | (issue date − first credit line) / 365.25 | ≈ **10.0** years | More history gives the lender more evidence |
| `open_account_ratio` | open ÷ total accounts | 8 / 20 = **0.40** | How much of their credit is currently active |

Safeguards applied: divide only by a *positive* income or account count; set impossible values (negative DTI, ratio > 1) to missing in the analysis copy, **never** editing the raw data; turn infinities into missing values.

### Did the engineered features help?

**Economically, yes**; for the boosted trees, only a little:

- Loan-to-income has a medium Information Value (0.106), and in the regression every +10 percentage points of LTI multiplies the odds of default by about 1.18.
- But adding the three ratios to LightGBM improved AUC by only **0.0014**. The trees could already rebuild "loan ÷ income" from loan amount and income.
- Lesson: **a feature can be economically meaningful without adding much predictive power** to a flexible model. This is a great interview talking point.

---

## 9. Correlated features we dropped from the regression

| Pair | Correlation | Decision |
|---|---:|---|
| FICO low vs FICO high | 1.00 | Keep only the midpoint |
| Loan amount vs installment | 0.98 | Keep the amount (the installment is derived from it) |
| Loan-to-income vs payment-to-income | 0.97 | Keep loan-to-income in the borrower-only model |
| DTI vs combined debt burden | 0.91 | Keep DTI |
| Income vs log income | Spearman 1.00 | Keep log income |

---

Back to [Home](Home) · Next: [Data Traps →](Data-Traps-Leakage-Censoring-and-Selection-Bias)

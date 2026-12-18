# Lending Club Credit-Risk Project: Wiki

Welcome! This wiki explains the [All-Lending-Club](https://github.com/Harsh54pro/All-Lending-Club) project so that **someone fresh out of college can follow every step**, even without a banking or machine-learning background.

The main repository has the code and results. This wiki has the *explanations*: what a lender does, what every column and buzzword means, and why each modelling decision was made.

---

## The project in one paragraph

Lending Club was an online lending marketplace in the US. We have its full history from 2007 to 2018: **2.26 million loans it approved** and **27.6 million applications it rejected**. We ask four questions, one after another:

1. **RQ1 – Who got approved?** Reverse-engineer the rules Lending Club seems to have used.
2. **RQ2 – Who defaulted?** Find what predicts a borrower failing to repay, and build models that predict it.
3. **RQ3 – How do we pick the safest loans?** Choose a portfolio with as few defaults as possible while still lending a required amount.
4. **RQ4 – How do we make the most money?** Choose loans by expected *profit* instead of risk, and compare the two approaches.

---

## Suggested reading order

| # | Page | What you'll learn |
|---|---|---|
| 1 | [Lending 101: How a Lender Decides](Lending-101-How-a-Lender-Decides) | The life of a loan from application to repayment or default, and how a lender makes money |
| 2 | [Glossary A to Z](Glossary-A-to-Z) | A plain-English dictionary of every buzzword in the project |
| 3 | [Dataset and Features Explained](Dataset-and-Features-Explained) | Every column used, what it means, and the engineered features with worked examples |
| 4 | [Data Traps: Leakage, Censoring and Selection Bias](Data-Traps-Leakage-Censoring-and-Selection-Bias) | The mistakes that make credit models look great in a notebook and fail in real life |
| 5 | [Models and Metrics Explained](Models-and-Metrics-Explained) | Logistic regression, WOE/IV, LightGBM, AUC, calibration, SHAP and more, with intuition first |
| 6 | [Portfolio Selection and Risk Appetite](Portfolio-Selection-and-Risk-Appetite) | How predictions become approve/decline decisions under real constraints (RQ3) |
| 7 | [Loan Economics: Profit and NPV](Loan-Economics-Profit-and-NPV) | Expected loss, LGD, discounting, break-even PD and expected profit (RQ4) |
| 8 | [Project Walkthrough: RQ1 to RQ4](Project-Walkthrough-RQ1-to-RQ4) | The full story with the key numbers and charts |
| 9 | [Interview Questions and Answers](Interview-Questions-and-Answers) | Questions an interviewer is likely to ask about this project, with answers |

---

## Key numbers at a glance

| | |
|---|---|
| Approved loans / rejected applications | 2,260,701 / 27,648,741 |
| Loans used for modelling (mature 36-month, 2007–2015) | 621,022 |
| Best 2015 out-of-time AUC (contract-aware LightGBM) | 0.686 (Lending Club sub-grade: 0.678) |
| Fewer defaults vs sub-grade at 80% approval | 567 (95% CI 381–752) |
| 2015 approximate NPV: accept all → risk-ranked at 72% approval | −$7.9M → +$14.8M |

> **Disclaimer:** All results are retrospective analyses of historical, publicly available data for learning purposes. They are not financial advice or a validated production lending policy.

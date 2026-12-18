# Lending 101: How a Lender Decides

This page explains the lending business in plain English. Once you understand *what a lender is trying to do*, every modelling step in this project makes sense.

---

## 1. What is a loan, from the lender's side?

A lender gives you money today, and you promise to pay it back **plus interest** over time. For the lender, the loan is a *bet*:

- **If you repay**, the lender earns the interest. That is the reward.
- **If you stop paying (default)**, the lender loses most of the money still owed. That is the risk.

The whole craft of lending is pricing and choosing these bets so that **the interest earned from good borrowers more than covers the losses from bad ones**.

### A tiny example

A lender makes 100 loans of $10,000 at 12% interest for 3 years.

- 85 borrowers repay. Each pays back about $11,957 in total, so the lender earns about **$1,957 of interest per loan**: $166,000 in total.
- 15 borrowers default. On average they had repaid some principal before stopping, and the lender loses about **$5,000 per loan**: $75,000 in total.
- Net result: about **+$91,000** before costs.

If 30 borrowers had defaulted instead of 15, the lender would **lose** money: 70 × $1,957 − 30 × $5,000 ≈ −$13,000. **A few percentage points of default rate make the difference between profit and loss.** That is why predicting default matters so much.

---

## 2. The life of a loan

```
Application → Underwriting → Approve/Decline → Pricing (grade, rate)
     → Funding (issue) → Monthly repayments → Fully Paid
                                     ↘ Late → Default → Charged Off → Recoveries / Collections
```

| Stage | What happens | Project columns involved |
|---|---|---|
| **Application** | The borrower asks for an amount and states income, job, housing and purpose | `loan_amnt`, `annual_inc`, `emp_length`, `home_ownership`, `purpose` |
| **Credit bureau check** | The lender pulls the borrower's credit report and score | `fico_range_low/high`, `inq_last_6mths`, `delinq_2yrs`, `revol_util`, `open_acc`, `pub_rec` … |
| **Underwriting** | The lender decides whether the borrower meets its rules and how risky they are | (decision: accepted vs rejected file) |
| **Pricing** | A risky borrower is charged a higher rate. Lending Club assigned a **grade** (A–G) and **sub-grade** (A1–G5) | `grade`, `sub_grade`, `int_rate`, `installment` |
| **Funding / issue** | Money is paid out. The issue month is the loan's **vintage** | `funded_amnt`, `issue_d`, `term` |
| **Repayment** | The borrower pays a fixed monthly **installment** (EMI) | `total_pymnt`, `total_rec_prncp`, `total_rec_int` |
| **Delinquency** | Payments are late: grace period, then 16–30 days, then 31–120 days | `loan_status` = Late… |
| **Default / charge-off** | The lender gives up on normal repayment and writes the loan off its books | `loan_status` = Charged Off / Default |
| **Recovery** | Collection agencies or settlements recover part of what is owed | `recoveries`, `collection_recovery_fee` |

---

## 3. The "Five Cs of Credit": how underwriters think

Traditional bank underwriting judges every borrower on five things. Each one maps to features in this project.

| C | Question the lender asks | Project features |
|---|---|---|
| **Character** | Has this person repaid debts before? | FICO score, delinquencies, public records, bankruptcies, credit history length |
| **Capacity** | Can they afford another monthly payment? | Income, DTI, loan-to-income, payment-to-income |
| **Capital** | Do they have savings or assets as a buffer? | Home ownership (a weak proxy) |
| **Collateral** | Is there something to seize if they don't pay? | None, because Lending Club loans are **unsecured** |
| **Conditions** | What is the loan for, and what is the economic climate? | `purpose`, `term`, issue year (vintage) |

Because these loans are **unsecured** (no house or car backing them), the lender gets back very little after a default. In this data, about 90% of the exposure is lost (see LGD). That makes choosing the right borrowers even more important.

---

## 4. How Lending Club was different from a bank

Lending Club (2007–2020) ran a **peer-to-peer (P2P) marketplace**:

- Borrowers applied online for unsecured personal loans of $500 to $40,000, over **36 or 60 months**.
- Lending Club graded each loan and set its interest rate.
- **Investors** (individuals and institutions) chose which loans to fund and received the repayments.
- Lending Club earned **fees** (an origination fee from borrowers and a servicing fee from investors) rather than taking most of the credit risk itself.

In this project we take the view of a **whole-loan investor**: someone who funds the entire loan and keeps all its cash flows. That is why RQ4 measures profit from the investor's side, not Lending Club's fee income.

---

## 5. The two mistakes a lender can make

| | Borrower would **repay** | Borrower would **default** |
|---|---|---|
| **Approve** | ✅ Earn interest | ❌ **Credit loss**: lose most of the money still owed |
| **Decline** | ❌ **Opportunity cost**: lose interest you could have earned | ✅ Loss avoided |

These two mistakes cost very different amounts. In this data, a good loan earns about **+10%** of its principal over its life, while a bad loan loses about **−41%**. One default can wipe out the profit from roughly four good loans. That is why:

- **Accuracy is a useless metric here.** Predicting "nobody defaults" is 85% accurate and approves every bad loan.
- The real question is **where to draw the approval line**, and that depends on money, not just on probabilities. That is the subject of RQ3 and RQ4.

---

## 6. Risk-based pricing

Riskier borrowers pay higher interest rates. In this data, defaulters paid on average **2.4 percentage points more interest** than borrowers who repaid. Pricing helps, but only up to a point: past a certain risk level, no reasonable interest rate covers the expected loss. Then the right answer is to decline the loan.

RQ4 makes this exact with the **break-even PD**: the highest default probability at which a given loan still makes money at its interest rate.

---

## 7. Portfolio thinking

A lender never makes a single loan. It builds a **portfolio** under constraints:

- **Volume target:** "We need to approve 80% of applications to keep the business growing."
- **Capital budget:** "We have $2.9 billion to lend."
- **Risk appetite:** "The average default rate of our book must stay below 10%."

RQ3 and RQ4 turn the model's predictions into the best portfolio under each of these constraints.

---

Next: [Glossary A to Z →](Glossary-A-to-Z)

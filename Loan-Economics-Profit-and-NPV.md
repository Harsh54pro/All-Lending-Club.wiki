# Loan Economics: Profit and NPV (RQ4)

RQ3 counted defaults. But lenders are paid in dollars, not in avoided defaults. This page turns loans into money: how much each one really earned, what we *expected* it to earn, and which selection policy made the most.

**Point of view:** an investor who funds a whole loan and keeps all its cash flows.

---

## 1. The building blocks: PD × LGD × EAD

The standard banking formula (also used in the Basel rules):

```
Expected Loss = PD × LGD × EAD
```

| Term | Question | Measured in this data (training defaults) |
|---|---|---|
| **PD**, Probability of Default | How likely is a default? | From the models (~13% on average) |
| **EAD**, Exposure at Default | How much is still owed when they stop paying? | Funded − principal repaid ≈ **59% of the loan** on average |
| **LGD**, Loss Given Default | What share of that exposure is lost after recoveries? | ≈ **90%** (recoveries are small: loans are unsecured) |

**Worked example:** a $10,000 loan with PD 12%. If it defaults, about $5,900 is still owed, and about 90% of that ($5,300) is lost. Expected loss ≈ 0.12 × $5,300 ≈ **$636**.

So a defaulted loan typically loses about **53% of its original amount**, not 100%: borrowers usually pay for a while before stopping.

---

## 2. Checking the accounting first

Before building on the payment columns, we confirmed what they mean:

```
total_pymnt = principal received + interest received + late fees + recoveries
```

This held to the cent for 100% of loans. Two consequences:
- `total_pymnt` **already includes recoveries**. Adding recoveries again would double-count.
- Collection fees are **not** deducted from it, so we subtract them once.

> Lesson: always reconcile financial columns before using them. A double-counted recovery inflates profit silently.

---

## 3. From cash to value: discounting and NPV

$1 received in three years is worth less than $1 today, because you could have invested it elsewhere. **Discounting** converts future cash into today's dollars:

```
Present value = cash / (1 + rate)^years        e.g. $1,000 in 1 year at 5% = $952
```

For each loan we reconstructed an **approximate NPV**:

```
NPV ≈ PV(regular payments, spread evenly over the months paid)
    + PV(net recoveries, assumed 6 months after the last payment)
    − funded amount
    − 1% upfront cost
```

Base assumptions: 5% annual discount rate, 1% upfront cost, 6-month recovery delay. These are **assumptions**, so they are varied later in the sensitivity analysis.

**2015 accept-all portfolio:** $3.62B funded, approximate NPV **−$7.9M**. Good loans created about +$216M and defaults destroyed about −$224M. Lending to *everyone* in 2015 was slightly value-destroying under these assumptions.

---

## 4. Payoffs: what does each outcome pay?

For each loan we need two numbers, estimated **only from 2007–2013 loans** (no peeking at 2015):

- **G**: discounted profit **if the loan is repaid** (good)
- **B**: discounted profit **if the loan defaults** (bad, usually negative)

The training loans were grouped by **interest-rate band × loan-size band**, and the average payoff ratio was computed for each group. On average, good loans earn about **+10%** of the funded amount and defaults about **−41%**.

**Shrinkage:** some groups have very few loans (e.g., a 24%+ rate with a $20–25k amount: 5 defaults). Their averages are noisy, so each group's estimate is pulled towards the overall average:

```
shrunk mean = (n × group mean + 100 × overall mean) / (n + 100)
```

Big groups keep their own average; tiny groups borrow strength from the whole.

---

## 5. Expected profit and break-even PD

```
Expected profit  EP = (1 − PD) × G + PD × B − cost
Break-even PD    p* = (G − cost) / (G − B)
```

**Worked example:** G = +$1,200, B = −$5,000, cost = $100.
- If PD = 12%: EP = 0.88 × 1,200 + 0.12 × (−5,000) − 100 = 1,056 − 600 − 100 = **+$356** → approve
- Break-even: p* = (1,200 − 100) / (1,200 + 5,000) = **17.7%**. Any borrower with PD below 17.7% is expected to be profitable *at this loan's interest rate*.

**Why higher rates allow riskier borrowers:** a higher rate raises G, which raises the break-even PD. Average break-even PD rose from **5.9%** for loans under 8% interest to **32.5%** for loans at 20–24%. That is risk-based pricing in one number.

---

## 6. The big lesson: estimated profit ≠ real profit

**Policy:** approve every loan with positive expected profit (203,617 loans, 72%).

| | Expected profit | Approx. realised NPV |
|---|---:|---:|
| Accept all | $58.2M | **−$7.9M** |
| Positive-EP policy | $73.2M | **+$7.9M** |

The policy did improve on accept-all (+$15.8M), but the model **expected $65M more than it delivered**. Splitting that gap:

| Source of error | $M | Share |
|---|---:|---:|
| PD error (more defaults than predicted) | 34.0 | 52% |
| Payoff error (losses on defaulted high-rate loans worse than estimated) | 31.3 | 48% |

**Both** the probability model and the money model need to be right. Optimising an estimate is not the same as optimising reality.

---

## 7. Risk ranking vs profit ranking

![NPV by policy](https://raw.githubusercontent.com/Harsh54pro/All-Lending-Club/main/results/figures/05_rq4_profit/fig29_cell56_fixed_volume_economic_policy_comparison.png)

| Retention | Best policy (realised NPV) |
|---|---|
| 10–40% (scarce capital) | **Profit-based** ranking (e.g., $10.1M vs $9.0M at 40%) |
| 50–90% | **Risk-based** ranking (peak **$14.9M** at 70%) |

At the same 203,617 loans, risk ranking made **$14.8M** vs **$7.9M** for profit ranking, despite *lower* expected profit, because the profit model's optimism (Section 6) led it into riskier, higher-rate loans.

**Fixes that worked (retrospectively):**
- **PD stress × 1.2** on the profit policy: NPV $7.9M → **$13.9M**
- **Joint optimisation** (maximise profit subject to both a capital budget *and* a risk-appetite limit): best compliant result **$14.5M** (50% budget, 12.5% appetite)

---

## 8. Sensitivity: do the conclusions survive different assumptions?

12 scenarios were tested: funding rate 3/5/7/9%, origination cost 0/1/2%, recovery delay 0/6/12 months, conservative cash-flow timing, PD stress, and a combined adverse case.

| Scenario | Accept-all NPV | Profit policy | Risk policy |
|---|---:|---:|---:|
| Base (5%) | −$7.9M | +$7.9M | +$14.8M |
| Funding 3% | +$69.7M | +$73.1M | +$76.9M |
| Funding 9% | −$151.9M | −$12.0M | −$20.8M |
| No origination cost | +$28.3M | +$36.1M | +$41.3M |
| Combined adverse | −$118.9M | −$6.5M | −$14.8M |

- **Both policies beat accept-all in all 12 scenarios.**
- **Neither policy wins everywhere.** Profit ranking wins in 5 of 12 scenarios, typically the harsh ones.
- **The cost of funding is the biggest driver.** At 3% almost everything is profitable; at 9% almost nothing is.
- In bad scenarios a smart policy **reduces losses**; it doesn't create profit.

---

## 9. One-sentence summary

> Default probability alone does not decide profitability: revenue, loss severity, timing, funding cost and model error all matter. Simple risk ranking with a safety buffer was surprisingly hard to beat.

---

Back to [Home](Home) · Next: [Walkthrough RQ1 to RQ4 →](Project-Walkthrough-RQ1-to-RQ4)

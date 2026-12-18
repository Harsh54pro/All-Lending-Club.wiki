# Portfolio Selection and Risk Appetite (RQ3)

A PD model on its own doesn't approve anyone. This page explains how predicted probabilities become **approve/decline decisions** under real business constraints, and what happened when we tried that on the 2015 loans.

**Setting:** 283,026 loans from 2015 (36-month terms), $3.62 billion lent, observed default rate 14.89%. Five frozen scores are compared: Lending Club sub-grade, logistic regression, borrower-only LightGBM, borrower + sub-grade ("Hybrid") and contract-aware LightGBM ("Contract").

> Think of this as a **second screen**: Lending Club already approved these loans. We ask which of them a smarter investor would have kept.

---

## 1. Why you need a constraint

If the only goal is "minimise defaults", the answer is trivial: **approve nobody**. Zero loans, zero defaults, zero business. Real lenders work under constraints:

| Constraint | Business language | Maths |
|---|---|---|
| **Volume** | "Approve 80% of applications" | Choose exactly K loans |
| **Capital** | "Deploy at least $2.9B" | Total dollars ≥ B |
| **Risk appetite** | "Average PD of the book ≤ 10%" | Mean predicted PD ≤ τ |

---

## 2. Fixed volume: approve the K safest loans

**Rule:** sort loans by predicted PD and approve the lowest K.

**Why it is optimal (the exchange argument):** if you approved a loan with PD 12% and declined one with PD 8%, swapping them lowers expected defaults without changing the count. Keep swapping until nothing improves, and you end up with exactly the K lowest PDs.

**Ties:** Lending Club's sub-grade gives thousands of loans the same score, so ties are broken randomly (with a fixed seed), never using the actual outcome.

### Results: observed default rate (%) by approval rate

| Approve | LC sub-grade | Logit | Borrower-only | Hybrid | Contract |
|---:|---:|---:|---:|---:|---:|
| 10% | 3.52 | 4.25 | 3.78 | **3.06** | 3.24 |
| 50% | 8.26 | 9.34 | 8.88 | 8.26 | **8.16** |
| 80% | 11.93 | 12.33 | 12.12 | 11.69 | **11.68** |
| 100% | 14.89 | 14.89 | 14.89 | 14.89 | 14.89 |

![Approval trade-offs](https://raw.githubusercontent.com/Harsh54pro/All-Lending-Club/main/results/figures/04_rq3_default_min/fig23_cell45_approval_volume_tradeoffs.png)

### Two different "improvements"; don't mix them up

At 80% approval with the Contract model:
- **vs approving everyone:** default rate 14.89% → 11.68% (−21.6%). Most of this comes from *simply lending less*.
- **vs Lending Club's sub-grade at the same 80%:** 27,008 → 26,441 defaults, so **567 fewer**. This is the gain from *better ranking*, the fair comparison.

### Opportunity cost

Declining 20% of loans with the Contract model excluded 15,691 defaulters **and 40,915 good borrowers**. Every policy turns some good customers away; the question is whether that trade pays. RQ4 answers it in dollars.

---

## 3. Is "567 fewer defaults" real or luck? The paired test

Both policies choose from the *same* loans, so compare them **loan by loan**. The two policies agree on most loans. Look only where they **disagree**:

- Loans the sub-grade approved and Contract declined that **defaulted**: n₊ = 4,753 (defaults Contract avoided)
- Loans Contract approved and the sub-grade declined that **defaulted**: n₋ = 4,186 (defaults Contract added)

If the two policies were equally good, each discordant default would be a 50/50 coin flip between the two sides. An **exact binomial test** checks whether 4,753 vs 4,186 is too lopsided for that. It is (p < 0.00001).

- **Bootstrap 95% CI** for the net difference: **381 to 752** fewer defaults.
- **Holm correction:** 20 tests were run (4 challengers × 5 approval levels), so the p-values were adjusted to avoid lucky "discoveries".

**Verdict:** both Hybrid and Contract significantly beat the sub-grade at 70%, 80%, 90% and 95% approval, but **not at 50%**. Logistic regression and the borrower-only model were significantly *worse* than the sub-grade at most levels.

---

## 4. Capital constraint: count vs dollars

Now the target is "lend at least 80% of the capital ($2.9B)". Loans have different sizes, so **what you minimise matters**:

| Objective | Sort by | Effect |
|---|---|---|
| **A:** minimise expected *number* of defaults | PD ÷ loan size | Favours **big loans**: fewer loans reach the budget |
| **B:** minimise expected *defaulted dollars* | PD | Spreads money over **more, smaller loans** |

**Example:** five $5,000 loans at 5% PD give 0.25 expected defaults and $1,250 expected defaulted principal. One $25,000 loan at 10% PD gives just 0.10 expected defaults but $2,500 expected defaulted principal. Objective A prefers the single big loan; objective B prefers the five small ones.

**Result (Contract model, 80% capital):** objective B kept **43,368 more loans** and had **$36.4M less defaulted principal**, even though it included 4,793 *more* defaulting loans. **Choosing the objective is a business decision, not a technical one.**

Technically this is a *covering knapsack* problem. Sorting by cost per dollar and taking whole loans until the target is met is a fast **greedy** approximation.

---

## 5. Risk appetite and stress testing

**Rule:** approve as many loans as possible while the **average predicted PD stays ≤ 10%**. Sorting by PD and taking the longest prefix whose average stays under 10% is exact.

**What happened:** all five models' portfolios **breached** the 10% limit in reality (observed 11.1–11.9%), because every model *underpredicted* 2015 risk (see calibration).

**Stress test:** multiply every PD by 1.1 or 1.2 before selecting.

| Contract model, 10% appetite | Loans approved | Observed default | Within limit? |
|---|---:|---:|---|
| No stress | 226,477 (80.0%) | 11.68% | ❌ |
| PD × 1.1 | 203,252 (71.8%) | 10.61% | ❌ |
| PD × 1.2 | 182,580 (64.5%) | 9.76% | ✅ |

A 20% safety margin kept every model within the limit, **at the cost of about 44,000 fewer loans** for the Contract model. Buffers buy safety with volume.

> Caveat: choosing 1.2 after seeing 2015 outcomes is not independent validation. A new vintage would be needed to confirm it.

---

## 6. Summary

| Question | Answer |
|---|---|
| Does risk-based selection reduce defaults? | Yes, though partly just by lending less |
| Does a better model help at equal volume? | Yes: 567 fewer defaults at 80% (significant) |
| Does minimising default count minimise dollar losses? | No; the objective changes the loan-size mix |
| Does a good AUC guarantee staying within a risk limit? | No; calibration matters. Use stress buffers |
| Is the safest portfolio the most profitable? | Not answered here; see [Loan Economics (RQ4)](Loan-Economics-Profit-and-NPV) |

---

Back to [Home](Home) · Next: [Loan Economics →](Loan-Economics-Profit-and-NPV)

# Interview Questions and Answers

Questions an interviewer is likely to ask about this project, with short answers you can explain in your own words. Grouped from basic to advanced.

---

## Basics

**Q: Explain the project in 30 seconds.**
> I used 2.26 million Lending Club loans and 27.6 million rejected applications to study the full lending decision. First I reverse-engineered the approval patterns. Then I modelled default with logistic regression and LightGBM, validated on a later year. Finally I turned the predictions into portfolio decisions under volume, capital and risk constraints, and compared selecting loans by risk against selecting them by expected profit, in dollars.

**Q: How did you define default?**
> Charged Off and Default = 1, Fully Paid = 0. Loans still running (Current, Late, Grace) were excluded because their outcome isn't known yet.

**Q: Why not just use all loans with a known outcome?**
> Because of right-censoring. In recent vintages the loans that have already finished are mostly early defaults and early prepayments, which gives a biased sample. I kept only mature cohorts, where 99.98% of outcomes are known.

**Q: Why didn't you report accuracy?**
> 85% of loans are repaid, so predicting "no default" for everyone is 85% accurate and useless. I used AUC/Gini/KS for ranking, Brier/log loss/calibration for probability quality, and NPV for business value.

---

## Data and features

**Q: What is data leakage? Did you find any?**
> Using information that isn't available at decision time. Examples here: `last_pymnt_d` is missing only for defaulters, and `policy_code` perfectly separates accepted from rejected records. I sorted every column into application-time, contract-time and post-issuance buckets, and never used post-issuance fields as predictors.

**Q: Which features mattered most?**
> In the borrower-only model: FICO, income, recent credit inquiries, loan-to-income and loan purpose (SHAP). Once Lending Club's grade was added, it took over much of FICO's role.

**Q: Your loan-to-income ratio was economically meaningful but added almost no AUC. Why?**
> Gradient-boosted trees can approximate the ratio from its parts (loan amount and income). A feature can be interpretable and important in a regression and still add little to a flexible model. Both facts are true at once.

**Q: How did you handle missing values?**
> I kept them as missing. For example, "months since last delinquency" is missing mostly because there was no delinquency, and filling it with 0 would invert its meaning. LightGBM handles missing values natively, and categorical "missing" was kept as its own level.

**Q: Why log income?**
> Diminishing returns: going from $20k to $40k changes risk much more than going from $200k to $220k. The default rate flattens at high incomes, and the log captures that.

---

## Modelling

**Q: Why both logistic regression and LightGBM?**
> Logistic regression is interpretable and the industry-standard baseline. LightGBM captures non-linear effects and interactions. Comparing them shows how much the extra complexity buys: about +0.012 AUC over the logistic baseline on 2015.

**Q: Why a time-based split instead of a random one?**
> A lender always predicts the future, and the economy and underwriting change over time. A random split leaks future patterns into training. I trained on 2007–13, tuned on 2014 and tested once on 2015.

**Q: Your AUC is 0.686. Isn't that low?**
> For unsecured consumer loans that have already passed the lender's screening, using only application data, it's in a normal range. The fair comparison is against the incumbent: Lending Club's own sub-grade scores 0.678, and combining it with our model beats both.

**Q: What is calibration and why does it matter here?**
> Whether a predicted 10% really means 10%. Ranking (AUC) is enough to decide *who* is safer, but pricing, risk limits and profit need the *level* to be right. After calibration the models still underpredicted 2015 defaults by about 1.4–1.9 points, so I stress-tested PDs in the policy work.

**Q: Did you use SMOTE or class weights?**
> No. They distort predicted probabilities, and the policy stages need well-calibrated absolute probabilities. Gradient boosting with log loss handles a 15% positive rate fine.

**Q: What is SHAP, and what are its limits?**
> It splits each prediction into additive feature contributions, based on Shapley values from game theory. It explains *the model*, not causation, and correlated features share credit. FICO's attribution dropped about 70% once grade was added, because they carry overlapping information.

**Q: How did you check stability over time?**
> PSI/CSI between training and 2014: 27 of 29 features were stable (<0.10), and score PSI was ≈0.006. But a stable input distribution didn't prevent 2015 defaults coming in higher than predicted, so monitoring outcomes matters too.

---

## Policy and business

**Q: How do you turn a PD model into lending decisions?**
> By adding a constraint. With a fixed number of approvals, approve the K lowest PDs, which is provably optimal by an exchange argument. With a capital budget it becomes a knapsack-type problem, solved greedily. With a risk appetite, approve the largest set whose average PD stays under the limit.

**Q: How did you know your model's improvement over Lending Club's grade wasn't luck?**
> A paired test: both policies choose from the same loans, so I looked only at the loans where they disagreed and used an exact binomial test, a bootstrap confidence interval (381–752 fewer defaults at 80%) and Holm correction for the 20 comparisons.

**Q: Why might minimising the number of defaults be the wrong objective?**
> Under a capital target it favours fewer, bigger loans, so dollar losses can be larger. Minimising expected defaulted dollars produced $36M less defaulted principal with 43k more, smaller loans.

**Q: Explain expected loss.**
> EL = PD × LGD × EAD. Here, a defaulted loan still owed about 59% of its principal (EAD), and about 90% of that was lost (LGD), so a default cost roughly 53% of the original loan.

**Q: What is a break-even PD?**
> The default probability at which a loan's expected profit is zero: (G − cost) / (G − B), where G is the payoff if repaid and B the payoff if it defaults. Higher interest raises G, so riskier borrowers can be profitable at higher rates. That is risk-based pricing.

**Q: Did profit-based selection beat risk-based selection?**
> Not always. At 72% retention, risk ranking gave about $14.8M NPV against $7.9M for profit ranking, because the profit model was $65M too optimistic (half PD error, half payoff error). Profit ranking won when capital was scarce. A PD stress or a joint risk-and-profit constraint closed most of the gap.

**Q: What was the most important business insight?**
> Optimising an *estimate* of profit is not the same as optimising profit. Model error, calibration and financial assumptions, especially the cost of funding, decide which policy wins. Simple, well-buffered risk ranking was surprisingly hard to beat.

---

## Limitations and next steps

**Q: What are the main limitations?**
> Only approved loans (selection bias, no reject inference). Retrospective rather than true point-in-time validation. NPV is reconstructed under assumptions. Greedy optimisation without optimality guarantees. No fairness audit.

**Q: What would you do next?**
> Survival or competing-risk models, to use the still-running loans and model default *timing*. Validation on a newer vintage. Reject inference with explicit assumptions. Exact integer optimisation. A fairness and compliance review. And a monitoring dashboard for drift and calibration.

---

Back to [Home](Home)

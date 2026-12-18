# Glossary A to Z

A plain-English dictionary of every term used in this project. Each entry says **what it is**, and where helpful, **a tiny example** and **where it shows up in the project**.

Categories: 🏦 banking/lending · 📊 statistics/econometrics · 🤖 machine learning · 💰 finance/economics · 🧹 data

---

## A

**Accept-all policy** 💰: A baseline policy that approves every loan in the evaluation set. Any smarter policy should beat it. In 2015 accept-all had a default rate of 14.9% and an approximate NPV of −$7.9M.

**Acceptance share** 🏦: Accepted records ÷ (accepted + rejected records) in a group. It is *not* exactly the true approval rate, because one person can apply several times and the two files use different dates. *RQ1.*

**Amortization** 💰: Paying a loan off through equal monthly installments. Each installment is part interest and part principal. Early payments are mostly interest; later ones are mostly principal.

**Application-time feature** 🧹: Information known when the borrower applies (income, FICO, DTI). Only these may be used to predict default at decision time.

**AUC (ROC-AUC)** 🤖: The probability that the model gives a *randomly chosen defaulter* a higher risk score than a *randomly chosen non-defaulter*. 0.5 = coin flip, 1.0 = perfect. Credit models typically score 0.65–0.80. *Ours: 0.686 on 2015.*

**Average Precision (AP)** 🤖: The area under the precision-recall curve. It is useful when the "positive" class (defaults) is rare. A model with no skill scores AP equal to the default rate (≈0.15 here).

## B

**Baseline / benchmark** 🤖: A simple reference to beat. Ours are accept-all, logistic regression and **Lending Club's own sub-grade**.

**Basel (II/III)** 🏦: International banking rules. They define the standard credit-risk building blocks **PD, LGD and EAD**, which this project also uses.

**Binary classification** 🤖: Predicting one of two outcomes; here, default (1) vs repaid (0).

**Bootstrap** 📊: Estimating uncertainty by resampling the data many times with replacement and recomputing the statistic each time. *RQ3 paired confidence intervals.*

**Break-even PD** 💰: The default probability at which a loan's expected profit is exactly zero. If a borrower's predicted PD is below it, the loan is expected to make money. *RQ4.*

**Brier score** 🤖: The average of (predicted probability − actual outcome)². Lower is better. It measures how *accurate the probabilities* are, not just the ranking.

## C

**Calibration** 🤖: Whether predicted probabilities match reality. If the model says 10% for 1,000 loans, about 100 of them should default. A model can rank loans well (high AUC) and still be badly calibrated.

**Calibration curve / reliability diagram** 🤖: A plot of predicted PD against observed default rate in groups. A perfect model sits on the diagonal. Points above the diagonal mean the model **underpredicts** risk.

**Capital budget / capital constraint** 💰: A limit on the total dollars that can be lent. *RQ3 and RQ4.*

**Capital-weighted default rate** 💰: The share of *dollars* (not loans) that went to loans that defaulted.

**Censoring (right-censoring)** 🧹: When the story isn't finished yet. A loan issued in 2018 that is "Current" in 2019 might still default later. Treating it as "good" is wrong. See [Data Traps](Data-Traps-Leakage-Censoring-and-Selection-Bias).

**Charge-off** 🏦: When a lender gives up on collecting a loan normally and writes it off as a loss. In this project, `Charged Off` counts as a **default**.

**Chronological (out-of-time) split** 🤖: Train on older loans and test on newer ones, so the model is judged the way it would be used in practice: on the future. Ours: train 2007–2013, validate 2014, test 2015.

**Coefficient** 📊: In a regression, the number that says how much the outcome (here, log-odds of acceptance or default) changes when a feature increases by one unit, with the other features held fixed.

**Collateral** 🏦: An asset pledged against a loan, such as a house or car. Lending Club loans had **none**: they were *unsecured*.

**Collections** 🏦: The process of recovering money from defaulted borrowers, often through agencies that charge a fee (`collection_recovery_fee`).

**Confidence interval (CI)** 📊: A range that likely contains the true value. "567 fewer defaults, 95% CI 381–752" means the improvement is very unlikely to be zero.

**Contract-aware model** 🤖: A model that also uses the *terms Lending Club assigned* (grade, sub-grade, interest rate, installment). It is more accurate, but it can only be used *after* pricing.

**Correlation (Pearson / Spearman)** 📊: How strongly two variables move together, from −1 to +1. Pearson measures straight-line relationships. Spearman measures any always-increasing or always-decreasing relationship, using ranks.

**Credit bureau** 🏦: A company (Experian, Equifax, TransUnion) that keeps people's credit histories and produces credit reports.

**Credit history length** 🏦: Time since the borrower opened their first credit account. A longer history gives the lender more evidence.

**Credit inquiry (hard pull)** 🏦: Recorded when a lender checks your credit because you applied for credit. Many recent inquiries can signal "credit hunger". `inq_last_6mths`.

**CSI (Characteristic Stability Index)** 🤖: Same formula as PSI, applied to one input feature, to check whether its distribution shifted over time.

## D

**Decision population** 🤖: The set of loans the policy chooses from. In RQ3/RQ4 it is the 283,026 loans from 2015.

**Default** 🏦: Failure to repay as agreed. **Our label:** `default = 1` if the status is *Charged Off* or *Default*; `0` if *Fully Paid*.

**Delinquency** 🏦: Being late on a payment. `delinq_2yrs` counts 30+ day late events in the past 2 years.

**Discount rate** 💰: The return you could earn elsewhere (the *opportunity cost* of money). It is used to convert future cash into today's value. *Base case: 5% a year.*

**DTI (Debt-to-Income)** 🏦: Monthly debt payments ÷ monthly gross income × 100. *Example: $1,500 of debt payments on $6,000 of income → DTI 25%.*

## E

**EAD (Exposure at Default)** 💰: How much is still owed when the borrower defaults. Our proxy: funded amount − principal repaid. On average it was **59% of the original loan**.

**Early stopping** 🤖: Stop adding trees once validation performance stops improving. This prevents overfitting.

**Econometrics** 📊: Statistics applied to economic questions, focused on *interpretable relationships* (coefficients, odds ratios) rather than only prediction.

**EMI / installment** 💰: The fixed monthly payment. Formula: `P × r(1+r)^n / ((1+r)^n − 1)`. *Example: $10,000 at 12%/year for 36 months → r = 1%/month → $332.14 a month.*

**Endogenous variable** 📊: A variable that is itself the *result* of the process you're studying. The interest rate is endogenous, because Lending Club set it *based on* its risk estimate. So "high rate → default" is not a causal story.

**Expected Loss (EL)** 💰: `EL = PD × LGD × EAD`. *Example: PD 10%, EAD $6,000, LGD 90% → EL = $540.*

**Expected profit (EP)** 💰: `(1 − PD) × profit-if-repaid + PD × loss-if-default − costs`. *RQ4.*

## F

**False positive / false negative** 🤖: Flagging a good borrower as risky (lost business), or missing a risky borrower (credit loss).

**Feature** 🧹: An input variable to a model (a column).

**Feature ablation** 🤖: Remove or add groups of features to measure what each group really contributes. *RQ2 Cell 25.*

**Feature engineering** 🧹: Creating new, more informative features from raw ones, such as loan-to-income. See [Dataset and Features](Dataset-and-Features-Explained).

**FICO score** 🏦: The most common US credit score, from 300 to 850. Higher means safer. Lending Club recorded a range (`fico_range_low/high`); we use the midpoint.

**Fixed effects (year)** 📊: A separate intercept for each year, so a regression isn't confused by year-to-year changes.

**Fully Paid** 🏦: The loan was repaid in full (`default = 0`).

**Funded amount** 💰: The money actually lent out. It is usually equal to the requested `loan_amnt`.

## G

**Gini coefficient** 🤖: `2 × AUC − 1`. The banking industry often reports Gini instead of AUC. *AUC 0.686 → Gini 0.371.*

**GLM (Generalized Linear Model)** 📊: The family that includes logistic regression. *RQ1 uses a weighted binomial GLM.*

**Grade / sub-grade** 🏦: Lending Club's risk rating: A (safest) to G, and 35 sub-grades A1–G5. It sets the interest rate. **Our main benchmark.**

**Gradient boosting** 🤖: Builds many small decision trees one after another. Each new tree corrects the errors of the trees before it. LightGBM and XGBoost are fast implementations.

**Greedy algorithm** 💰: Take the best-looking option at each step (e.g., the best profit-per-dollar loan) until the budget runs out. It is fast, but not always perfectly optimal.

## H

**Holdout / test set** 🤖: Data kept aside until the end to judge the final model honestly. *Ours: 2015 loans.*

**Holm correction** 📊: An adjustment to p-values when you run many tests at once, so you don't "find" improvements by luck. *RQ3: 20 tests.*

**Home ownership** 🏦: RENT, MORTGAGE or OWN. A weak signal of financial stability.

**Hyperparameter** 🤖: A setting chosen *before* training (tree depth, learning rate), not learned from the data.

## I

**Imputation** 🧹: Filling in missing values. Tree models here handle missing values natively, so we mostly didn't impute.

**Independent (borrower-only) model** 🤖: A model using only borrower information, *not* Lending Club's grade or rate. It is useful as an independent second opinion.

**Information Value (IV)** 📊: A single number for how well a feature separates good from bad borrowers. Rough guide: <0.02 useless, 0.02–0.1 weak, 0.1–0.3 medium, 0.3–0.5 strong, >0.5 suspicious (check for leakage).

**Interaction** 📊: When the effect of one feature depends on another (e.g., high DTI hurts more at low income).

**Interest rate** 💰: The yearly price of borrowing. Lending Club rates ran from about 5% to 31%.

**Isotonic regression** 🤖: A calibration method that fits a flexible, always-increasing mapping from score to probability.

## K

**Knapsack problem** 💰: Choose items (loans) with values (profit) and weights (dollars) to get the most total value within a capacity (the budget). *RQ4 capital-constrained optimisation.*

**KS statistic** 🤖: The maximum gap between the cumulative score distributions of defaulters and non-defaulters. Common in banking; higher means better separation.

## L

**Lagrangian / shadow price** 💰: A way to fold constraints into the objective by putting a "price" on breaking them. *RQ4 joint risk–profit optimisation.*

**Leakage (target leakage)** 🧹: Using information that would not be available at decision time, such as payments made *after* the loan was issued. It makes a model look brilliant on paper and useless in practice.

**LGD (Loss Given Default)** 💰: The share of the exposure that is lost after recoveries. **About 90% here**, because the loans are unsecured.

**LightGBM** 🤖: A fast gradient-boosting library from Microsoft. Our main ML model.

**Log loss (cross-entropy)** 🤖: A penalty for confident wrong probabilities. Lower is better. It is the objective the boosting models minimise.

**Log-odds (logit)** 📊: `ln(p / (1 − p))`. Logistic regression is linear on this scale.

**Logistic regression** 📊: The classic model for yes/no outcomes. It outputs a probability through the S-shaped sigmoid curve.

**Loan status** 🏦: Fully Paid, Current, Late, In Grace Period, Charged Off, Default…

**Loan-to-income (LTI)** 🏦: Loan amount ÷ annual income. *$15,000 / $60,000 = 0.25.*

## M

**Mature cohort** 🧹: A vintage old enough that almost all of its loans have finished (been repaid or defaulted). *We use 36-month loans issued up to 2015.*

**Missing indicator** 🧹: Missing data can itself carry information (e.g., missing employment length → higher default rate).

**Multicollinearity** 📊: When features are highly correlated with each other. Regression coefficients become unstable. Diagnosed with VIF.

## N

**NPV (Net Present Value)** 💰: The sum of all of a loan's cash flows, each discounted to today, minus the money lent. Positive NPV means the loan created value. *$1,000 received in one year at a 5% discount rate is worth $952 today.*

## O

**Odds / odds ratio (OR)** 📊: Odds = p / (1 − p). PD 20% → odds 0.25. An OR of 2 means the odds double: 0.25 → 0.5, i.e., PD 20% → 33%.

**One-hot encoding** 🧹: Turning a category (e.g., `purpose`) into 0/1 columns, one per value.

**Opportunity cost** 💰: The profit you give up by *not* lending to a good borrower.

**Origination** 🏦: Creating and funding a new loan. The *origination fee/cost* is charged at the start. *Base case: 1% of principal.*

**Out-of-time validation** 🤖: See *Chronological split*.

**Overfitting** 🤖: Memorising the training data instead of learning general patterns. Spotted by a big train-vs-validation gap.

## P

**p-value** 📊: If there were truly no effect, the probability of seeing a result at least this extreme. A small p-value (<0.05) is evidence against "no effect".

**Paired test** 📊: Comparing two policies on the *same* loans, which makes the test much more precise. *RQ3: exact binomial test on the loans where the two policies disagree.*

**PD (Probability of Default)** 🏦: The predicted chance a borrower defaults. Here it is a **lifetime** PD over the 36-month term, not a 12-month regulatory PD.

**Platt scaling** 🤖: Calibration by fitting a small logistic regression on the model's log-odds.

**Policy code** 🧹: A column that perfectly separates accepted from rejected records, which is leakage. **Excluded** from models.

**Portfolio** 💰: The set of loans a lender holds.

**Prepayment** 💰: Paying a loan off early. The lender then earns *less interest* than scheduled.

**Principal** 💰: The amount borrowed (excluding interest).

**PSI (Population Stability Index)** 🤖: `Σ (new% − old%) × ln(new% / old%)` over bins. It measures how much a distribution has shifted. <0.10 stable, 0.10–0.25 moderate, >0.25 large shift.

**Pseudo-R²** 📊: A goodness-of-fit measure for logistic models. It is **not** the same as R² in linear regression.

**Public record** 🏦: A court record such as a bankruptcy, judgment or tax lien (`pub_rec`).

## R

**Recovery** 🏦: Money collected after a charge-off.

**Regularisation (L1/L2)** 🤖: A penalty on model complexity to reduce overfitting.

**Reject inference** 🏦: Methods for guessing how *rejected* applicants would have performed. **Not done here**, because their outcomes are unknown, so we make no claims about them.

**Risk appetite** 💰: The maximum average default risk the lender will accept (e.g., 10%). *RQ3, RQ4.*

**Risk-based pricing** 🏦: Charging riskier borrowers higher interest.

**Revolving credit / revolving balance** 🏦: Credit you can reuse, like credit cards. The balance is the amount currently owed on it.

**Revolving utilisation** 🏦: Revolving balance ÷ credit limit. *$3,000 used of a $10,000 limit = 30%.* High utilisation means little spare borrowing room.

## S

**Sample weights** 📊: Give each sampled row a weight so the sample represents the original population. *RQ1: accepted rows weigh 22.6 and rejected rows 138.2.*

**Selection bias** 🧹: We only see repayment outcomes for loans that were *approved*. A model trained on them describes approved borrowers, not all applicants.

**Sensitivity analysis** 💰: Rerun the analysis under different assumptions (funding rate, costs, delays) to see whether the conclusion survives. *RQ4: 12 scenarios.*

**Separation (perfect/quasi)** 📊: When a category almost perfectly predicts the outcome, logistic regression coefficients blow up towards infinity. *Seen in RQ1 for missing/negative DTI.*

**SHAP** 🤖: Splits each individual prediction into contributions from each feature (based on game theory). It answers "why did the model flag *this* borrower?"

**Shrinkage** 📊: Pull estimates from small groups towards the overall average so that a few noisy loans don't dominate. *RQ4 payoff segments.*

**SMD (Standardised Mean Difference)** 📊: (mean of defaulters − mean of non-defaulters) ÷ pooled standard deviation. A unit-free size of the difference.

**Stress testing** 💰: Ask "what if things are worse than predicted?". Here, multiply every PD by 1.1 or 1.2 and see whether the portfolio stays within limits.

**Sub-grade benchmark** 🤖: In this project, each sub-grade mapped to its historical default rate on the training years. It is used as Lending Club's "model".

## T

**Target** 🤖: The outcome being predicted (`default`).

**Term** 🏦: Loan length: 36 or 60 months.

**Train / validation / test** 🤖: Train fits the model, validation tunes it, and test gives the final honest grade.

## U

**Underwriting** 🏦: The lender's process of assessing an applicant and deciding whether to approve them, and on what terms.

**Unsecured loan** 🏦: A loan with no collateral.

## V

**Verification status** 🏦: Whether Lending Club checked the borrower's income (Verified, Source Verified, Not Verified).

**VIF (Variance Inflation Factor)** 📊: `1 / (1 − R²)`, where R² comes from predicting one feature from all the others. VIF 5 means 80% of that feature is explained by the rest. Above 5–10 is a warning.

**Vintage** 🏦: All loans issued in the same period (e.g., the 2015 vintage). Different vintages behave differently because the economy and the rules change.

## W

**Weight of Evidence (WOE)** 📊: For a bin of a feature, `ln(% of all good borrowers in the bin ÷ % of all bad borrowers in the bin)`. Positive means safer than average, negative means riskier. *Example: a bin with 10% of goods and 20% of bads → WOE = ln(0.5) = −0.69.*

**Winsorisation** 🧹: Capping extreme values at a percentile. *Deliberately **not** done here, because extreme values can be genuine risk signals.*

## X

**XGBoost** 🤖: Another popular gradient-boosting library. Here it was used as a comparison to LightGBM; the results were nearly identical.

---

Back to [Home](Home) · Next: [Dataset and Features →](Dataset-and-Features-Explained)

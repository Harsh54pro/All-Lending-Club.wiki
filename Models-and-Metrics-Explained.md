# Models and Metrics Explained

Intuition first, maths second. Each section says what the method does, why it was used here, and what we found.

---

## Part A: The econometric toolkit

### 1. Logistic regression

**Intuition:** Add up "risk points" from each feature, then squash the total into a probability between 0 and 1 with the S-shaped *sigmoid* curve.

```
log-odds = β0 + β1·FICO + β2·log(income) + β3·DTI + ...
PD = 1 / (1 + e^(−log-odds))
```

**Why use it:** It is transparent. Each coefficient has a meaning, and regulators and credit committees understand it. It is the industry's traditional scorecard model.

**Reading a coefficient as an odds ratio:** Odds ratio = e^β. An odds ratio of 1.18 for loan-to-income (per +10 percentage points) means the *odds* of default are 18% higher, all else equal.

> Odds vs probability: PD 20% → odds 0.20/0.80 = 0.25. Multiply the odds by 1.18 → 0.295 → PD 22.8%. The odds rise 18%, but the probability rises only 2.8 points.

**Where used:**
- **RQ1:** a weighted logistic model (GLM) of *acceptance* with amount, DTI and employment bands plus year fixed effects. Very low DTI (0–5%) had 76% lower odds of acceptance than 15–20%, and DTI ≥ 100% had 99% lower odds.
- **RQ2:** linear, quadratic and interaction logistic models of *default*. 2015 AUC 0.653: the interpretable baseline.

**Gotcha we hit: separation.** In RQ1 the "missing DTI" and "negative DTI" categories almost perfectly predicted the outcome, and their coefficients exploded (±30 on the log-odds scale). Such coefficients are unreliable and were flagged rather than interpreted.

### 2. Weight of Evidence (WOE) and Information Value (IV)

**Intuition:** Cut a feature into bins. For each bin, ask: *is this bin over-represented among bad borrowers or among good ones?*

```
WOE(bin) = ln( %of all goods in bin / %of all bads in bin )
IV       = Σ (%goods − %bads) × WOE
```

| Example bin | % of goods | % of bads | WOE | Meaning |
|---|---:|---:|---:|---|
| FICO 760+ | 8% | 3% | +0.98 | Much safer than average |
| FICO 660–670 | 16% | 24% | −0.41 | Riskier than average |

*(Illustrative numbers.)*

**Why use it:** It is the classic way banks screen variables for scorecards. It handles non-linear patterns and missing values, and it gives one comparable strength number per feature. Here (training data): sub-grade 0.36 and grade 0.33 were "strong", followed by term 0.15, FICO 0.12 and loan-to-income 0.11 ("medium"). DTI, utilisation, income and inquiries were each around 0.04 ("weak" on their own).

### 3. VIF: are my features telling the same story?

```
VIF_j = 1 / (1 − R²_j)     (R²_j from predicting feature j using all other features)
```

VIF 1 = unique information. VIF 5 = 80% explained by the others. Above 5–10, coefficients become unstable. Used to settle on a lean regression specification (FICO midpoint, log income, DTI, LTI, utilisation, ...).

---

## Part B: Machine learning

### 4. Gradient boosting (LightGBM and XGBoost)

**Intuition:** Build a small decision tree. Look at where it is wrong. Build the next tree to fix those errors. Repeat hundreds of times, adding the trees together with a small learning rate.

**Why it beats logistic regression:** It finds non-linear effects (e.g., risk that flattens at high income) and interactions automatically, and it handles missing values natively.

**Settings used:** learning rate 0.03, up to 2,000 trees with **early stopping** on 2014 log loss, depth 6, 80% row and column sampling, L1/L2 regularisation. LightGBM and XGBoost gave almost identical results; LightGBM was kept because its train-vs-validation gap was smaller.

### 5. Three information sets: the key experimental design

| Model | Uses | Question it answers |
|---|---|---|
| **Independent** | Borrower data only (23 features) | Can we judge risk *without* Lending Club's opinion? |
| **Independent + sub-grade** | + Lending Club's sub-grade | Does combining our model with Lending Club's grade help? |
| **Contract-aware** | + grade, sub-grade, rate, installment, payment-to-income, verification (29) | What is the best possible score *after* pricing? |

### 6. Hyperparameter tuning

Six configurations were compared (shallow trees, bigger leaves, stronger regularisation, higher capacity...). Gains were tiny (+0.0004 AUC at most), and the high-capacity model overfit more. **Lesson: the data, not the tuning, limits performance.** Tuning was deliberately stopped there.

---

## Part C: How do we know a model is good?

### 7. Ranking metrics: does it put risky people above safe people?

| Metric | Intuition | Ours (2015, best) |
|---|---|---:|
| **AUC** | P(random defaulter scored riskier than random good borrower) | 0.686 |
| **Gini** | 2·AUC − 1; banks' favourite | 0.371 |
| **KS** | Biggest gap between the score distributions of bads and goods | 0.270 |
| **Average precision** | Precision–recall area; no-skill = default rate (0.149) | 0.260 |

> Is AUC 0.686 good? For **unsecured consumer loans using only application data**, after Lending Club has *already* removed the riskiest applicants, yes, that is in a normal range. The comparison that matters is against the benchmark: Lending Club's sub-grade scores **0.678**.

### 8. Probability metrics: are the numbers themselves right?

- **Brier score:** mean of (p − y)². Ours ≈ 0.120.
- **Log loss:** punishes confident mistakes hard. Ours ≈ 0.394.
- **Calibration curve:** predicted vs observed default rate by group.

### 9. Calibration

A model can rank perfectly and still say 10% when the truth is 15%. For pricing and profit, **the level matters**, not just the order.

Methods tried (fitted on 2014):
- **Intercept shift:** move every log-odds by the same constant so the average matches.
- **Platt scaling:** a small logistic regression on the log-odds (a shift plus a stretch).
- **Isotonic regression:** a flexible step function. It did not help here.

**Finding:** Calibration improved Brier and log loss, but on 2015 the models still **underpredicted defaults by about 1.4–1.9 percentage points**. 2015 was simply a worse year than 2014. This is why RQ3/RQ4 test **PD stress** (multiplying PDs by 1.1–1.2).

![2015 ROC and calibration](https://raw.githubusercontent.com/Harsh54pro/All-Lending-Club/main/results/figures/03_rq2_modelling/fig22_cell42_2015_out_of_time_roc_and_calibration.png)

### 10. Stability: PSI and CSI

```
PSI = Σ over bins (new% − old%) × ln(new% / old%)
```

| PSI | Meaning |
|---|---|
| < 0.10 | Stable |
| 0.10–0.25 | Moderate shift, so watch it |
| > 0.25 | Large shift, so investigate or retrain |

Training vs 2014: 27 of 29 features stable; `mths_since_last_record` (0.153) and `verification_status` (0.125) moderate. Score PSI ≈ 0.006. Stable *inputs* still don't guarantee a stable *default rate*, as the 2015 underprediction shows.

---

## Part D: Explaining the model

### 11. SHAP values

**Intuition (from game theory):** Treat the features as players who together produce a prediction. Each feature's SHAP value is its fair share of the push **away from the average prediction**.

For one borrower: *base risk + FICO effect + income effect + … = this borrower's predicted log-odds.*

**Borrower-only model, top drivers (share of total attribution):**

| Feature | Share |
|---|---:|
| FICO | 20.0% |
| log income | 12.0% |
| inquiries (6 months) | 9.7% |
| loan-to-income | 7.6% |
| purpose | 6.6% |

When grade and interest rate are added, **FICO's importance drops by about 70%**, because the grade already contains most of the FICO information. Correlated features share credit.

![SHAP beeswarm](https://raw.githubusercontent.com/Harsh54pro/All-Lending-Club/main/results/figures/03_rq2_modelling/fig18_cell39_shap_beeswarm_independent_model.png)

*How to read the beeswarm:* each dot is a borrower. Red = high feature value, blue = low. Dots to the right push towards default. For FICO, the red (high-score) dots sit on the left: a high FICO lowers risk.

> SHAP explains **the model**, not causation in the real world.

---

## Final scoreboard (2015 out-of-time test)

| Model | AUC | Brier | Log loss |
|---|---:|---:|---:|
| Contract-aware LightGBM (calibrated) | **0.6856** | 0.1202 | 0.3944 |
| Independent + sub-grade (calibrated) | 0.6843 | **0.1202** | **0.3943** |
| Lending Club sub-grade | 0.6784 | 0.1215 | 0.3985 |
| Independent LightGBM (calibrated) | 0.6653 | 0.1215 | 0.3994 |
| Linear logistic | 0.6529 | 0.1226 | 0.4040 |

**Takeaways:** ML beats regression, and combining our model with Lending Club's grade beats both. Our borrower-only model alone does **not** beat Lending Club's grade. That is an honest result, not a failure.

---

Back to [Home](Home) · Next: [Portfolio Selection →](Portfolio-Selection-and-Risk-Appetite)

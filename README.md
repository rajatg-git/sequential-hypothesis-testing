# sequential-hypothesis-testing
# Applied Hypothesis Testing, Power Analysis & Wald's SPRT

An end-to-end statistical inference and A/B testing study evaluating whether an educational hint intervention improves subsequent problem-solving accuracy, using empirical baselines from the **ASSISTments 2009** dataset.

Built as a course project for **MT3194 (Statistical Inference)** at IISER Pune.

---

## Problem Setup

In an EdTech tutoring workflow, a student who struggles on problem $i$ and requests one or more hints (`hint_count > 0`) is evaluated on whether they solve the **next problem ($i+1$)** correctly on their first attempt (`correct = 1`).

Filtering the ASSISTments 2009 transactional log chronologically per student yields **79,008 eligible attempts** with an empirical baseline success rate of **$p_A = 28.35\%$**. We design a rigorous one-sided test ($H_0: p_A = p_B$, $H_1: p_B > p_A$) to detect a **+2% absolute Minimum Detectable Effect** ($p_B = 30.35\%$) at $\alpha = 0.05$ and $80\%$ power ($\beta = 0.20$).

---

## Key Results

| Metric / Method | Value |
| :--- | :--- |
| Filtered Dataset Size (ASSISTments 2009) | 79,008 eligible attempts |
| Empirical Baseline Success Rate ($p_A$) | 28.35% |
| Target Variant Rate ($p_B$, +2% MDE) | 30.35% |
| Significance Level ($\alpha$) / Target Power ($1 - \beta$) | 0.05 / 80% |
| Fixed-Horizon Required Sample Size ($n$ per group) | ~7,000 attempts |
| Wald's SPRT Decision Boundaries ($A, B$) | $A \approx 2.77$, $B \approx -1.56$ |
| SPRT Early Stopping Point (Simulated at $p_1 = 0.3035$) | **2,969 attempts** (>4,000 samples saved) |

---

## Visual Summary

### 1. Exploratory Data Analysis — Hint Usage Distribution
Most eligible students request between 1 and 3 hints per problem, supporting the modeling simplification of treating hint exposure as a binary trigger in the baseline experiment.

![Distribution of Hint Usage](figures/hint_histogram.png)

### 2. Sample-Size Planning — Monte Carlo Power Simulation
Using 10,000 independent simulated A/B tests per sample size $n$, the empirical power curve confirms the analytical derivation: detecting a +2% lift at 80% power requires roughly **7,000 eligible attempts per group**.

![Monte Carlo Power Curve](figures/power_curve.png)

### 3. Sequential Testing — Wald's SPRT
Continuous "peeking" in fixed-horizon tests inflates the false-positive rate well above 5%. Deriving Wald's Log-Likelihood Ratio ($LLR_n$) with static stopping boundaries ($A = \ln\frac{1-\beta}{\alpha} \approx 2.77$, $B = \ln\frac{\beta}{1-\alpha} \approx -1.56$) allows real-time evaluation after every observation. Under the target effect ($p_1 = 0.3035$), the sequential test crosses boundary $A$ at **$n = 2,969$**, cutting the required sample size by more than half.

![Wald's SPRT Random Walk](figures/sprt_random_walk.png)

---

## Methodology Highlights

1. **Fixed-Horizon Hypothesis Testing:** Derived Maximum Likelihood Estimators ($\hat{p}_A$, $\hat{p}_B$, and pooled $\hat{p}_{\text{pool}}$) for independent Binomial trials and constructed the large-sample two-proportion $Z$-test via the Central Limit Theorem.
2. **Statistical vs. Practical Significance (Large-$n$ Fallacy):** Demonstrated analytically that at massive scale ($n = 5 \times 10^6$ per group), a practically negligible +0.05% lift yields $Z \approx 1.754 > 1.645$—highlighting why MDE-driven power planning is essential before running an experiment.
3. **Monte Carlo Power Analysis:** Simulated Bernoulli trials across increasing sample sizes (10,000 iterations each) to validate the theoretical minimum sample size formula.
4. **Wald's Sequential Probability Ratio Test (SPRT):** Derived the cumulative Log-Likelihood Ratio ($LLR_n$) and Wald's error-controlled boundaries to enable valid early stopping.

---

## Repository Structure

```text
├── figures/                  # Generated EDA, power curve, and SPRT plots
├── notebooks/
│   └── sequential_testing.ipynb
├── report.pdf                # Full mathematical derivations and write-up
├── requirements.txt
└── README.md

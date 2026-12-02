# Finding Causal Effects Without an Experiment: Matching, IV & Regression Discontinuity

When you can't run a randomized trial, how do you estimate what a treatment actually *did*? This project implements the core quasi-experimental toolkit on data where the true effect is known, so each estimator can be checked against the truth.

📓 [Notebook](notebooks/01_matching_bootstrap_event_study_iv_rdd.ipynb)

## Methods
- **Matching:** nearest-neighbor and k-NN matching on observed covariates (k-NN effect estimate **0.558**)
- **Bootstrap:** resampled variance of the estimators, which shrinks about **40×** from n = 100 to n = 5,000
- **Interrupted time series / event studies** around a policy change
- **Instrumental variables:** binned Wald estimator of **1.514**, cross-checked against two-stage least squares (**1.512**)
- **Regression discontinuity** at a treatment cutoff

## Correction log
**Binned IV estimate.** The original code averaged per-bin Wald estimates, but the top bin held a single observation with no untreated-instrument rows, so the result was `NaN`. The fix skips bins missing either instrument group and weights bins by size, so tiny edge bins can't dominate. The corrected estimate (1.514) matches 2SLS (1.512).

**Skills:** causal inference · matching · bootstrap · instrumental variables · regression discontinuity · debugging statistical code

<sub>Built for Experimental Design & Causality (DX702), M.S. in Data Science and Artificial Intelligence, Boston University, Summer 2026.</sub>

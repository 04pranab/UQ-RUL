# Results

All results are from the recorded notebook experiments (00–12). Test metrics use the official C-MAPSS test engines, with one prediction per engine at its final observed cycle. Model selection was frozen using validation data before test predictions were evaluated. Unless a table explicitly reports repeated-seed results, model rows are single-run results; do not interpret every row as a multi-seed estimate or a statistically established ranking.

## 1. Preprocessing probes (validation-cut RMSE, gradient-boosting probe)

Operating-condition normalisation matters on the multi-regime subsets, and the RUL cap matters on all of them.

| normalisation | FD001 | FD002 | FD003 | FD004 |
|---|---|---|---|---|
| global | 16.25 | 24.73 | 14.35 | 24.59 |
| minmax | 16.22 | 24.69 | 14.61 | 24.53 |
| condition | 16.25 | 20.29 | 14.35 | 18.85 |

| window L | FD001 | FD004 |
|---|---|---|
| 15 | 20.75 | 22.19 |
| 20 | 18.93 | 20.57 |
| 30 | 16.25 | 18.85 |
| 40 | 14.72 | 17.62 |
| 50 | 14.86 | 17.88 |

| RUL cap | FD001 | FD004 |
|---|---|---|
| 100 | 18.61 | 21.53 |
| 125 | 16.25 | 18.85 |
| 150 | 18.44 | 21.20 |
| uncapped | 27.21 | 31.17 |

Sensor-set choice changes the probe error by at most about 1.3% within a subset. A data-driven rule selects the same 14 sensors as the usual literature set in all four subsets.

## 2. Test accuracy

RMSE in cycles. Classical and neural baselines are single runs (seed 0). The validation-selected system is chosen by the frozen rule: FD001: GRU (5 seeds, validation RMSE 16.06); FD002: CAPTN (5 seeds, validation RMSE 21.80); FD003: CAPTN (5 seeds, validation RMSE 17.07); FD004: GRU (5 seeds, validation RMSE 18.70).

| model | FD001 | FD002 | FD003 | FD004 |
|---|---|---|---|---|
| Linear regression | 16.82 | 29.30 | 18.28 | 30.20 |
| Random forest | 13.56 | 27.02 | 14.92 | 27.30 |
| Gradient boosting | 13.51 | 26.53 | 14.46 | 26.77 |
| SVR | 15.70 | 28.20 | 17.44 | 29.53 |
| MLP (sklearn) | 16.00 | 29.28 | 16.80 | 27.22 |
| MLP (DL) | 15.10 | 27.90 | 15.12 | 27.28 |
| LSTM | 15.05 | 27.53 | 15.88 | 26.89 |
| GRU | 15.56 | 27.07 | 14.19 | 26.63 |
| 1D-CNN | 21.65 | 37.36 | 21.81 | 38.20 |
| TCN | 16.53 | 27.14 | 16.46 | 27.35 |
| CAPTN (single, seed 0) | 18.41 | 27.77 | 19.24 | 27.59 |
| CAPTN deep ensemble (M=5) | 17.52 | 27.23 | 19.10 | 27.89 |
| Validation-selected system | 15.46 | 27.23 | 19.10 | 26.67 |

![Test RMSE](../artifacts/figures/evaluation/model_comparison_rmse.png)

NASA score (lower is better):

| model | FD001 | FD002 | FD003 | FD004 |
|---|---|---|---|---|
| Linear regression | 459 | 12909 | 526 | 7710 |
| Random forest | 260 | 8323 | 358 | 5148 |
| Gradient boosting | 255 | 7384 | 325 | 5132 |
| SVR | 380 | 9981 | 1288 | 7307 |
| MLP (sklearn) | 407 | 16314 | 1536 | 4896 |
| MLP (DL) | 405 | 9718 | 488 | 5201 |
| LSTM | 320 | 8864 | 778 | 4793 |
| GRU | 383 | 8314 | 546 | 4676 |
| 1D-CNN | 729 | 53573 | 794 | 26689 |
| TCN | 744 | 8414 | 883 | 5078 |
| CAPTN (single, seed 0) | 1375 | 12242 | 1983 | 5122 |
| CAPTN deep ensemble (M=5) | 911 | 10523 | 1619 | 5839 |
| Validation-selected system | 412 | 10523 | 1619 | 4709 |

Gradient boosting has the lowest RMSE on FD001 and FD002, and the GRU on FD003 and FD004. The 1D-CNN is the weakest neural model. Differences among the best eight to ten models on FD002 and FD004 are small.

## 3. Multi-seed comparison (FD001, FD004; five seeds, mean ± sd)

| subset | model | parameters | validation RMSE | test RMSE |
|---|---|---|---|---|
| FD001 | 1D-CNN | 54,337 | 24.07 ± 1.58 | 21.95 ± 1.35 |
| FD001 | CAPTN (MSE, no UQ head) | 82,487 | 18.86 ± 0.55 | 17.89 ± 0.48 |
| FD001 | CAPTN (NLL) | 82,552 | 19.78 ± 0.89 | 18.73 ± 0.42 |
| FD001 | GRU | 44,545 | 16.06 ± 0.11 | 15.62 ± 0.25 |
| FD001 | TCN | 95,425 | 17.16 ± 0.28 | 16.68 ± 0.28 |
| FD004 | 1D-CNN | 54,337 | 23.96 ± 0.95 | 35.65 ± 1.68 |
| FD004 | CAPTN (MSE, no UQ head) | 82,487 | 20.72 ± 0.47 | 28.35 ± 0.86 |
| FD004 | CAPTN (NLL) | 82,552 | 21.59 ± 0.75 | 28.49 ± 0.62 |
| FD004 | GRU | 44,545 | 18.70 ± 0.15 | 26.82 ± 0.13 |
| FD004 | TCN | 95,425 | 19.86 ± 0.22 | 27.32 ± 0.41 |

Paired seed-level differences on test RMSE (positive means the other model is better; Holm correction over the comparisons shown):

| subset | comparison (CAPTN NLL − other) | mean ΔRMSE | CI95 low | CI95 high | Holm-adj. p (t-test) |
|---|---|---|---|---|---|
| FD001 | GRU | +3.11 | +2.40 | +3.82 | 0.0011 |
| FD001 | TCN | +2.05 | +1.31 | +2.79 | 0.0047 |
| FD001 | 1D-CNN | -3.22 | -5.14 | -1.30 | 0.0191 |
| FD001 | CAPTN (MSE, no UQ head) | +0.84 | +0.05 | +1.64 | 0.0423 |
| FD004 | GRU | +1.67 | +0.80 | +2.54 | 0.0178 |
| FD004 | TCN | +1.16 | +0.54 | +1.78 | 0.0178 |
| FD004 | 1D-CNN | -7.17 | -8.91 | -5.42 | 0.0013 |
| FD004 | CAPTN (MSE, no UQ head) | +0.14 | -0.90 | +1.18 | 0.7311 |

With five seeds the minimum attainable Wilcoxon p is 0.0625, so the t-test and the engine-level bootstrap carry the inference.

![Seed variability](../artifacts/figures/statistics/statistics_seed_variability.png)

## 4. Ablation of CAPTN (three seeds)

Full model validation-cut RMSE: FD001 20.22 ± 0.80, FD004 22.08 ± 0.50. ΔRMSE is the paired change relative to the full model; negative is better.

| group | variant | FD001 ΔRMSE | FD001 verdict | FD004 ΔRMSE | FD004 verdict |
|---|---|---|---|---|---|
| component | no sensor attention | -0.43 | no clear effect | +0.03 | no clear effect |
| component | no multi-scale | -0.42 | no clear effect | +0.04 | no clear effect |
| component | no dilated blocks | -2.56 | component hurts | -0.67 | component hurts |
| component | no GRU (pooling) | +1.33 | component helps | +1.40 | component helps |
| component | no condition input | -1.05 | component hurts | +0.01 | no clear effect |
| objective | no uncertainty head (MSE) | -1.29 | better than full | -1.46 | better than full |
| objective | + degradation-consistency (λ=0.1) | -0.92 | better than full | -0.31 | inconclusive (within seed noise) |
| window | window 20 | +1.30 | worse than full | +1.45 | worse than full |
| window | window 40 | -1.34 | better than full | -1.71 | better than full |
| window | window 50 | -2.02 | better than full | -2.15 | better than full |
| sensors | sensors: all 21 | +0.39 | inconclusive (within seed noise) | -0.49 | inconclusive (within seed noise) |
| sensors | sensors: non-constant | +0.33 | inconclusive (within seed noise) | -0.36 | inconclusive (within seed noise) |
| target | target: cap 100 | +0.76 | inconclusive (within seed noise) | +0.61 | inconclusive (within seed noise) |
| target | target: cap 150 | +1.35 | inconclusive (within seed noise) | +3.17 | worse than full |
| target | target: uncapped | +6.56 | worse than full | +18.63 | worse than full |

Only the GRU is clearly useful. Removing the dilated blocks, using plain MSE, and using longer windows all improve the full model; removing the RUL cap is by far the most harmful change.

## 5. Uncertainty on the official test engines

Intervals at 90% nominal coverage. PICP is coverage, MPIW the mean width in cycles.

| subset | interval | PICP90 | MPIW90 | calibration error | CRPS | Spearman(sigma, abs. error) |
|---|---|---|---|---|---|---|
| FD001 | single aleatoric (seed 0) | 0.98 | 82.8 | 0.123 | 10.41 | +0.33 |
| FD001 | ensemble epistemic only | 0.37 | 18.9 | 0.301 | 10.95 | +0.25 |
| FD001 | ensemble combined (raw sigma) | 0.89 | 54.1 | 0.024 | 9.54 | +0.25 |
| FD001 | ensemble combined × validation scale | 0.89 | 54.8 | 0.027 | 9.54 | +0.25 |
| FD002 | single aleatoric (seed 0) | 0.76 | 62.4 | 0.084 | 15.15 | -0.49 |
| FD002 | ensemble epistemic only | 0.43 | 16.3 | 0.268 | 15.97 | +0.29 |
| FD002 | ensemble combined (raw sigma) | 0.83 | 71.4 | 0.089 | 14.21 | +0.48 |
| FD002 | ensemble combined × validation scale | 0.80 | 60.8 | 0.080 | 14.25 | +0.48 |
| FD003 | single aleatoric (seed 0) | 0.85 | 59.1 | 0.044 | 10.78 | -0.48 |
| FD003 | ensemble epistemic only | 0.43 | 15.5 | 0.277 | 11.60 | +0.29 |
| FD003 | ensemble combined (raw sigma) | 0.73 | 37.3 | 0.084 | 10.53 | +0.08 |
| FD003 | ensemble combined × validation scale | 0.78 | 45.0 | 0.063 | 10.38 | +0.08 |
| FD004 | single aleatoric (seed 0) | 0.88 | 83.2 | 0.052 | 14.75 | +0.51 |
| FD004 | ensemble epistemic only | 0.40 | 16.6 | 0.315 | 17.87 | +0.07 |
| FD004 | ensemble combined (raw sigma) | 0.73 | 53.6 | 0.074 | 15.42 | +0.44 |
| FD004 | ensemble combined × validation scale | 0.75 | 58.4 | 0.068 | 15.28 | +0.44 |

![Reliability](../artifacts/figures/uncertainty/test_reliability_diagrams.png)

**Ensemble size (validation-cut windows).**

| subset | RMSE M=1 | RMSE M=3 | RMSE M=5 | CRPS M=1 | CRPS M=3 | CRPS M=5 |
|---|---|---|---|---|---|---|
| FD001 | 18.43 | 18.06 | 17.31 | 11.33 | 10.57 | 9.40 |
| FD002 | 19.86 | 18.50 | 18.97 | 11.35 | 10.43 | 10.60 |
| FD003 | 15.37 | 13.61 | 13.82 | 8.82 | 7.39 | 7.32 |
| FD004 | 20.87 | 19.43 | 18.82 | 12.53 | 10.82 | 9.97 |

Epistemic share of predictive variance at M = 5: FD001 0.114, FD002 0.073, FD003 0.195, FD004 0.129.

**Conformal recalibration (90%).** Split conformal intervals calibrated on the validation-cut windows of the same ensemble:

| subset | raw PICP | raw width | scaled PICP | scaled width | abs. conformal PICP | abs. conformal width | norm. conformal PICP | norm. conformal width |
|---|---|---|---|---|---|---|---|---|
| FD001 | 0.89 | 54.1 | 0.89 | 54.8 | 0.95 | 64.1 | 0.93 | 61.6 |
| FD002 | 0.83 | 71.4 | 0.80 | 60.8 | 0.83 | 72.4 | 0.82 | 68.7 |
| FD003 | 0.73 | 37.3 | 0.78 | 45.0 | 0.84 | 55.8 | 0.88 | 56.6 |
| FD004 | 0.73 | 53.6 | 0.75 | 58.4 | 0.79 | 70.7 | 0.77 | 61.6 |

Coverage improves on FD003 and FD004 but stays below nominal on FD002–FD004: validation residuals are not fully representative of test residuals, and windows from one engine are correlated.

**Abstention.** Test RMSE of the ensemble when only the engines with the lowest predicted sigma are kept (no labels are used to rank):

| subset | all engines | keep 80% (lowest sigma) | keep 50% (lowest sigma) |
|---|---|---|---|
| FD001 | 17.52 | 17.92 | 14.46 |
| FD002 | 27.23 | 25.70 | 16.77 |
| FD003 | 19.10 | 17.40 | 17.70 |
| FD004 | 27.89 | 27.71 | 18.67 |

## 6. Robustness

**Cross-subset transfer** (ratio is RMSE divided by the target subset's own within-subset model):

| relation | model | RMSE | ratio vs within-subset |
|---|---|---|---|
| cross-condition | CAPTN | 47.60 | 2.31 |
| cross-condition | GRU | 24.97 | 1.39 |
| cross-condition+fault | CAPTN | 45.57 | 2.19 |
| cross-condition+fault | GRU | 33.66 | 1.93 |
| cross-fault | CAPTN | 23.36 | 1.15 |
| cross-fault | GRU | 27.42 | 1.59 |

**Operating-regime hold-out (FD004, validation windows).**

| model | evaluation windows | n | RMSE | mean sigma |
|---|---|---|---|---|
| trained on all regimes | windows ending in SEEN regimes | 454 | 22.52 | 4.66 |
| trained on all regimes | windows ending in HELD-OUT regimes | 296 | 22.62 | 4.73 |
| trained without held-out regimes | windows ending in SEEN regimes | 454 | 22.11 | 11.76 |
| trained without held-out regimes | windows ending in HELD-OUT regimes | 296 | 20.67 | 11.54 |

Predicted sigma does not rise on unseen regimes.

**Sensor noise** (Gaussian, standard deviation in normalised units, validation windows, seed-0 models):

| subset | model | noise 0 | noise 0.2 | noise 0.5 | increase at 0.5 |
|---|---|---|---|---|---|
| FD001 | CAPTN | 20.00 | 20.51 | 21.84 | +9% |
| FD001 | GRU | 15.90 | 16.32 | 18.78 | +18% |
| FD002 | CAPTN | 21.74 | 22.03 | 23.17 | +7% |
| FD002 | GRU | 20.32 | 20.56 | 22.22 | +9% |
| FD003 | CAPTN | 17.46 | 19.33 | 28.34 | +62% |
| FD003 | GRU | 15.15 | 16.31 | 20.24 | +34% |
| FD004 | CAPTN | 22.56 | 22.61 | 23.97 | +6% |
| FD004 | GRU | 18.80 | 19.48 | 21.82 | +16% |

## 7. Interpretability

Spearman agreement of sensor-importance measures with permutation importance:

| subset | attention vs permutation | grad×input vs permutation |
|---|---|---|
| FD001 | -0.22 | +0.19 |
| FD002 | +0.33 | +0.59 |
| FD003 | +0.17 | +0.45 |
| FD004 | -0.03 | +0.36 |

Attention weights agree poorly with permutation importance and are not used as explanations.

## 8. Checks

Automated checks in notebooks 03–10: 261 run, 261 passed (`artifacts/tables/10_consolidated_test_report.csv`).

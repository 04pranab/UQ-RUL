# Final Report

## 1. Objective

This study evaluates whether uncertainty-aware temporal deep learning improves remaining useful life (RUL) prediction on the NASA C-MAPSS turbofan benchmark relative to classical machine-learning and simpler neural baselines. It also examines whether the predictive uncertainty produced by a probabilistic model is informative and adequately calibrated under the evaluated conditions.

The benchmark covers FD001, FD002, FD003, and FD004.

## 2. Experimental approach

The study compares five classical regressors, five neural architectures, and the proposed Condition-Aware Probabilistic Temporal Network (CAPTN).

The experiments use an engine-level training/validation split, a common preprocessing pipeline, and validation-based model selection. Neural-model comparisons on FD001 and FD004 include five-seed experiments and paired statistical tests. Predictive uncertainty is evaluated on the official test engines after the selection procedure is frozen.

The detailed protocol, model definitions, metrics, and statistical procedures are provided in [methodology.md](methodology.md).

## 3. Official test results

The table reports RMSE in cycles. Classical and neural baseline rows are single runs (seed 0); the CAPTN ensemble row uses five members. The validation-selected system is selected independently for each subset using the documented validation rule. These rows are different evaluation summaries and should not be interpreted as a like-for-like multi-seed comparison.

| Model | FD001 | FD002 | FD003 | FD004 |
|---|---:|---:|---:|---:|
| Gradient Boosting | 13.51 | 26.53 | 14.46 | 26.77 |
| GRU | 15.56 | 27.07 | 14.19 | 26.63 |
| CAPTN ensemble (M = 5) | 17.52 | 27.23 | 19.10 | 27.89 |
| Validation-selected system | 15.46 | 27.23 | 19.10 | 26.67 |

### Main observations

1. **Single-run accuracy:** Gradient Boosting gives the lowest RMSE among the listed single-run baselines on FD001 and FD002. GRU gives the lowest on FD003 and FD004. CAPTN is not the lowest-RMSE model on any subset.
2. **Repeated-seed comparisons:** On FD001 and FD004, the five-seed CAPTN NLL variant has higher test RMSE than GRU by 3.11 and 1.67 cycles, respectively. The paired t-tests with Holm correction report adjusted p-values of 0.0011 and 0.0178.
3. **Ablations:** The GRU component is useful in the evaluated CAPTN configuration. Removing the dilated blocks or uncertainty head, and increasing the input window, improves validation-cut error in the reported ablations. These results do not establish that the same component effects will hold on other datasets.
4. **Preprocessing:** Operating-condition normalisation substantially reduces the gradient-boosting validation-probe error on FD002 and FD004. Removing the RUL cap increases probe error sharply.
5. **Predictive uncertainty:** The combined ensemble's nominal 90% intervals achieve 0.89 empirical coverage on FD001 and 0.73–0.83 on FD002–FD004. Conformal recalibration improves coverage on FD003 and FD004, but does not consistently attain the nominal level.
6. **Selective prediction:** Retaining the 50% of test engines with the lowest predicted sigma reduces RMSE on the retained subset for all four datasets. This is an empirical ranking/abstention result; it does not show that the uncertainty estimates are calibrated or that excluded engines can safely be ignored.

Full numerical results, including NASA scores, uncertainty metrics, ablations, robustness experiments, and interpretability analyses, are reported in [results.md](results.md).

## 4. Conclusions

Within the evaluated C-MAPSS experiments:

- Simpler models match or outperform CAPTN on point-prediction accuracy.
- Preprocessing and experimental protocol choices have substantial effects on measured performance.
- Ensemble uncertainty is more useful for ranking prediction difficulty in the reported abstention experiment than for delivering consistently calibrated prediction intervals.
- Calibration and generalisation must be evaluated on data representative of the intended deployment population before uncertainty intervals are used operationally.

The results do not demonstrate that CAPTN is a generally superior RUL predictor.

## 5. Limitations

The benchmark uses simulated degradation trajectories, has relatively small validation sets, and includes repeated-seed statistical comparisons for only selected neural models and subsets. Classical baselines are single runs in the main comparison. Conformal calibration is based on a limited number of correlated validation engines.

These constraints limit the strength and scope of the conclusions. See [limitations.md](limitations.md) for the full discussion.

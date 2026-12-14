# Limitations and Threats to Validity

The findings should be interpreted within the scope of the experiments that were run. This benchmark supports controlled comparisons on C-MAPSS; it does not establish operational readiness or universal superiority of any model.

## 1. Dataset and external validity

- **Simulated degradation:** NASA C-MAPSS is a simulated turbofan degradation benchmark. Results on these trajectories do not establish equivalent accuracy, calibration, or robustness on operational aircraft engines or real fleet data.
- **Cross-subset transfer:** Transfer between C-MAPSS subsets is a stress test between differently simulated populations. It is not a substitute for external validation on independently collected operational data.
- **Literature comparison:** Published C-MAPSS results were not reproduced in this project. Direct numerical comparisons with papers are unsafe unless dataset versions, splits, preprocessing, target conventions, and evaluation protocols match.

## 2. Validation and model selection

- **Small validation samples:** Each subset has approximately 20–50 validation engines. Validation estimates are therefore noisy, especially when comparing many configurations.
- **Correlated windows:** Multiple cut windows from the same engine are not independent observations. Treating them as independent would overstate the effective validation sample size.
- **Selection optimism:** Choosing among multiple models and configurations using a small validation set can produce optimistic validation estimates, even when official test data remain isolated.
- **Preprocessing probes:** The preprocessing probes use gradient boosting on summary features. Their conclusions need not transfer unchanged to temporal neural models; only some probe findings were re-tested in later experiments.

## 3. Model and statistical coverage

- **Seed coverage:** Five-seed statistical comparisons cover selected neural models on FD001 and FD004. Ablations use three seeds. The main classical-baseline results are single runs.
- **Limited tuning:** GRU and TCN tuning uses one-factor-at-a-time sweeps on FD001. Other baselines use the documented settings without an equally broad search.
- **Finite ensemble:** The ensemble contains five members of the same architecture, differing by seed. It does not represent uncertainty across model families or all plausible training procedures.
- **Robustness experiments:** Sensor-noise, operating-regime hold-out, and cross-subset transfer experiments use single seed-0 models on validation windows.

## 4. Target and uncertainty limitations

- **Capped target:** Training targets are capped at 125 cycles. Predictions and intervals above this cap should not be interpreted as well-supported estimates, and official test reference RUL values can exceed the cap.
- **Distributional assumption:** The probabilistic output uses a Gaussian assumption. Real prediction errors may be skewed, heavy-tailed, or otherwise inconsistent with this assumption.
- **Calibration sample:** Variance scaling and split-conformal recalibration use limited validation data. Conformal calibration uses 20–52 validation engines, with correlated windows; finite-sample guarantees do not automatically translate into reliable deployment-time coverage under distribution shift or dependence.
- **Abstention evaluation:** The uncertainty-based abstention result is assessed on one ensemble. Lower RMSE among retained test engines does not prove that rejected engines are unsafe, nor does it establish a safe operational rejection policy.
- **Unseen conditions:** In the reported regime-holdout experiment, predicted sigma does not reliably increase on unseen regimes. Uncertainty estimates should not be assumed to detect distribution shift.

## 5. Interpretability

Attention weights, permutation importance, and gradient-based saliency describe aspects of model behaviour. They do not establish physical causality. Correlated sensor measurements can share or redistribute importance, and attention weights should not be treated as standalone explanations.

## 6. Reproducibility and computational scope

The repository provides configuration files, notebooks, reports, and recorded experiment outputs. Raw C-MAPSS data and trained model checkpoints are not redistributed. Re-running the experiments requires obtaining the dataset separately and regenerating excluded outputs. Numerical results may vary with hardware, software versions, random-number implementations, and execution environment.

## 7. Appropriate interpretation

The results support a bounded conclusion: on the evaluated C-MAPSS protocol, simpler models can match or outperform CAPTN on point-prediction accuracy, while ensemble uncertainty is not consistently calibrated across all four subsets. Further work should use larger and more representative validation cohorts, independent operational datasets, stronger distribution-shift evaluation, and repeated experiments across a broader range of models before making deployment claims.

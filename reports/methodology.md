# Methodology

## 1. Problem

Each engine yields a multivariate series of three operating settings and 21 sensors per cycle. Training engines run to failure, so RUL at cycle t is T − t. Test engines are truncated at an unknown cycle, and the task is to predict the RUL there from the last L = 30 cycles. Training targets are capped: min(RUL, 125). Probabilistic models output the mean and variance of a Gaussian and are trained with the heteroscedastic negative log-likelihood.

Metrics: RMSE, MAE and the NASA asymmetric score, S = Σ (exp(−d/13) − 1 for d < 0, exp(d/10) − 1 otherwise), with d = predicted − true RUL. Uncertainty metrics: interval coverage (PICP) and mean width (MPIW) at 50/80/90/95%, calibration error (mean absolute gap between nominal and empirical coverage over 19 levels), Gaussian NLL, CRPS, and the Spearman correlation between predicted sigma and absolute error. Official protocol: one prediction per test engine at its last observed cycle.

## 2. Leakage control

- Engines, not windows, are split: 80% training and 20% validation engines, stratified by lifetime (split seed 42).
- Scalers, operating-condition clusters (k-means) and sensor sets are fitted on training engines only.
- Validation uses all windows for early stopping, and 15 test-like cut windows per engine (true RUL ≤ 150) for model comparison.
- Official test data are only transformed; reference RUL values are read after model selection is frozen on validation results.
- Selection rule: lowest mean validation-cut RMSE among deep-learning families, at least two seeds preferred, no test data used.
- 261 automated checks in notebooks 03–10 passed.

## 3. Preprocessing

- **Operating-condition normalisation:** each cycle is assigned to its nearest regime centre and sensors are standardised within regime. Probes: `results.md`, section 1.
- **Sensor selection:** five diagnostics per sensor on condition-normalised training trajectories (variance, per-engine monotone drift, sign consistency, drift-to-noise ratio, mutual information). A sensor is a trend sensor if its median absolute Spearman correlation with cycle is at least 0.3 and its drift-to-noise ratio at least 2.0. Sign consistency is diagnostic only.
- **Window and cap:** default L = 30 and cap 125; alternatives were probed (L ∈ 15–50, cap 100/125/150/none) and re-tested in the ablation.

## 4. Models

**Classical:** linear regression, random forest, gradient boosting, RBF-SVR and a scikit-learn MLP on 56 summary features per window.

**Neural baselines:** MLP, LSTM, GRU, 1D-CNN and TCN on the windowed input, trained with MSE. The GRU and TCN received one-factor-at-a-time sweeps on FD001 (hidden size or channels, depth, dropout, learning rate, batch size); the defaults were kept.

**CAPTN (82,552 parameters):** sensor attention (squeeze-and-excitation-style gate from window mean and standard deviation), per-step embedding with operating settings, multi-scale convolutions (kernels 3, 5, 7), FiLM conditioning on the last-step operating settings, dilated residual blocks (dilations 1, 2, 4), a GRU, a shared latent layer, and heads for the mean and a bounded log-variance. Five MSE warm-up epochs precede the Gaussian NLL. An optional degradation-consistency hinge penalises predicted RUL that increases with time.

| block | parameters |
|---|---|
| attn | 1,390 |
| embed | 1,080 |
| branches | 18,060 |
| bn0 | 120 |
| film | 480 |
| dil | 32,940 |
| gru | 24,192 |
| latent | 4,160 |
| mu | 65 |
| logvar | 65 |
| TOTAL | 82,552 |

![CAPTN architecture](../artifacts/figures/training/captn_architecture_diagram.png)

## 5. Training

AdamW (learning rate 0.001, weight decay 0.01), batch size 256, ReduceLROnPlateau (factor 0.5, patience 4), gradient clipping at 1.0, up to 60 epochs with early stopping (patience 10) on validation RMSE, no mixed precision. Seeds: global 42; ensembles 0–4; ablations 0–2; statistics 0–4. Hardware: RTX 3050 4 GB.

## 6. Uncertainty

- **Aleatoric:** learned variance of one model.
- **Epistemic:** spread of ensemble means over five seeds; the combined variance uses the law of total variance.
- **Variance scaling:** one scalar per subset fitted on validation data and applied unchanged to test data.
- **Split conformal:** calibrated on the validation-cut windows of the same ensemble, with absolute-residual and sigma-normalised scores (`scripts/conformal_analysis.py`).
- **Abstention:** test engines are ranked by predicted sigma (no labels used) and the RMSE of the retained fraction is reported.

## 7. Statistics

For FD001 and FD004, GRU, TCN, 1D-CNN and two CAPTN variants are trained with five seeds. Comparisons use paired t-tests with Holm correction, Wilcoxon tests and an engine-level bootstrap (5000 resamples). Ablations use three seeds with paired differences against the full model.

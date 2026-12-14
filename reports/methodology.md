# Methodology

## 1. Problem formulation

Each C-MAPSS engine is represented by a multivariate time series containing three operating settings and 21 sensor measurements per cycle. Training trajectories run to failure. If an engine fails at cycle T, its RUL at cycle t is:

\[
\operatorname{RUL}(t) = T - t.
\]

Training targets are capped at 125 cycles:

\[
y_t = \min(T-t, 125).
\]

Test trajectories are truncated at an unknown cycle. The task is to predict RUL at the final observed cycle using the most recent L = 30 cycles by default.

Probabilistic models predict a Gaussian mean and variance and are trained using heteroscedastic negative log-likelihood (NLL), with an initial MSE warm-up.

### Metrics

Point-prediction metrics are RMSE, MAE, and the NASA asymmetric score. For prediction error d = predicted RUL − true RUL:

\[
S = \sum_i
\begin{cases}
\exp(-d_i/13)-1, & d_i < 0, \\
\exp(d_i/10)-1, & d_i \geq 0.
\end{cases}
\]

Uncertainty metrics include prediction interval coverage probability (PICP), mean prediction interval width (MPIW), calibration error, Gaussian NLL, CRPS, and the Spearman correlation between predicted standard deviation (sigma) and absolute prediction error. Interval metrics are evaluated at nominal levels of 50%, 80%, 90%, and 95%. Calibration error is the mean absolute difference between nominal and empirical coverage over 19 levels.

The official test protocol produces one prediction per test engine, at its final observed cycle.

## 2. Leakage control and model selection

- **Engine-level split:** Training and validation are separated by engine, not by windows. The split assigns 80% of training engines to the training partition and 20% to validation, stratified by lifetime, using split seed 42.
- **Training-only preprocessing:** Scalers, operating-condition clusters (k-means), and sensor-selection rules are fitted using training engines only.
- **Validation evaluation:** Validation uses all available windows for early stopping and 15 test-like cut windows per validation engine for model comparison. The test-like cuts have true RUL no greater than 150 cycles.
- **Test isolation:** Official test inputs are transformed using the fitted preprocessing pipeline. Test reference RUL values are read only after model selection is frozen on validation results.
- **Selection rule:** Among the evaluated deep-learning families, selection is based on the lowest mean validation-cut RMSE. At least two seeds are preferred where available. Official test results are not used for selection.

The notebooks report 261 automated checks across notebooks 03–10; all 261 passed in the recorded run.

## 3. Preprocessing and feature engineering

### Operating-condition normalisation

Each cycle is assigned to its nearest operating-regime centre. Sensor values are standardised within the assigned regime. The number of regimes is configured per subset: one for FD001 and FD003, and six for FD002 and FD004.

### Sensor selection

Five diagnostics are computed per sensor on condition-normalised training trajectories: variance, per-engine monotone drift, sign consistency, drift-to-noise ratio, and mutual information.

A sensor is selected as a trend sensor when its median absolute Spearman correlation with cycle is at least 0.3 and its drift-to-noise ratio is at least 2.0. Sign consistency is used as a diagnostic, not as an additional selection threshold.

The data-driven rule selects the same 14 sensors as the commonly used literature set in all four subsets.

### Window length and target cap

The default input window is L = 30 cycles and the target cap is 125 cycles. The experiments probe window lengths of 15, 20, 30, 40, and 50 cycles, and RUL caps of 100, 125, 150, and no cap. See [results.md](results.md) for the measured outcomes.

## 4. Models

### Classical regression baselines

The classical models are linear regression, random forest, gradient boosting, RBF-kernel support vector regression (SVR), and a scikit-learn multilayer perceptron (MLP). They operate on 56 summary features extracted from each input window.

### Neural baselines

The temporal neural baselines are MLP, LSTM, GRU, 1D-CNN, and temporal convolutional network (TCN). They operate on windowed sensor inputs and are trained with MSE.

The GRU and TCN receive one-factor-at-a-time hyperparameter sweeps on FD001, covering hidden size or channel count, depth, dropout, learning rate, and batch size. The documented defaults are retained for the benchmark.

### Condition-Aware Probabilistic Temporal Network (CAPTN)

CAPTN has 82,552 trainable parameters in the reported configuration. Its components are:

1. A sensor-attention gate based on window-level means and standard deviations.
2. Per-step feature embedding that includes operating settings.
3. Multi-scale temporal convolution branches with kernel sizes 3, 5, and 7.
4. FiLM conditioning using the final-step operating settings.
5. Dilated residual blocks with dilation rates 1, 2, and 4.
6. A GRU temporal aggregation layer.
7. A shared latent representation with separate mean and bounded log-variance output heads.

Five MSE warm-up epochs precede Gaussian NLL training. An optional degradation-consistency hinge term penalises predicted RUL that increases with time.

| Component | Parameters |
|---|---:|
| Sensor attention | 1,390 |
| Embedding | 1,080 |
| Multi-scale branches | 18,060 |
| Initial batch normalisation | 120 |
| FiLM conditioning | 480 |
| Dilated residual blocks | 32,940 |
| GRU | 24,192 |
| Shared latent layer | 4,160 |
| Mean head | 65 |
| Log-variance head | 65 |
| **Total** | **82,552** |

![CAPTN architecture](../artifacts/figures/training/captn_architecture_diagram.png)

## 5. Training configuration

The recorded configuration uses:

| Setting | Value |
|---|---:|
| Optimiser | AdamW |
| Learning rate | 0.001 |
| Weight decay | 0.01 |
| Batch size | 256 |
| Maximum epochs | 60 |
| Early-stopping patience | 10 |
| Gradient clipping | 1.0 |
| Learning-rate scheduler | ReduceLROnPlateau |
| Scheduler factor | 0.5 |
| Scheduler patience | 4 |
| NLL warm-up | 5 epochs |
| Mixed precision | Disabled |

The recorded hardware configuration includes an NVIDIA RTX 3050 with 4 GB memory. Seeds are configured in config.yaml: global seed 42; multi-seed and ensemble runs use seeds 0–4; ablations use seeds 0–2. Statistical comparisons use seeds 0–4.

## 6. Uncertainty estimation and selective prediction

- **Aleatoric uncertainty:** Estimated from the variance predicted by an individual probabilistic model.
- **Epistemic uncertainty:** Estimated from the spread of predictive means across the five ensemble members.
- **Combined uncertainty:** Computed using the law of total variance to combine within-model and between-model variance.
- **Variance scaling:** A scalar per subset is fitted on validation data and applied unchanged to test predictions.
- **Split-conformal recalibration:** Calibration uses validation-cut residuals from the same ensemble, with absolute-residual and sigma-normalised scores. The implementation and reported procedure are described in the notebooks and results.
- **Abstention:** Test engines are ranked by predicted sigma, without using test labels for ranking. RMSE is then reported for the retained fraction.

The conformal experiment uses a limited validation sample with correlated windows. Its empirical coverage should therefore be interpreted with the limitations in [limitations.md](limitations.md), not as a guarantee of deployment-time coverage.

## 7. Statistical analysis

For FD001 and FD004, GRU, TCN, 1D-CNN, and two CAPTN variants are evaluated with five seeds. Comparisons include paired t-tests with Holm correction, Wilcoxon signed-rank tests, and engine-level bootstrap intervals based on 5,000 resamples.

Ablation experiments use three seeds and paired differences relative to the full CAPTN model. The statistical scope is limited to the evaluated models, subsets, and seeds; it does not establish universal model rankings.

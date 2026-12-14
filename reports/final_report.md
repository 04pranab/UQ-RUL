# Final report

## Objective

Assess whether uncertainty-aware temporal deep learning improves RUL prediction on C-MAPSS compared with simple baselines, and how reliable its predictive uncertainty is, under a leakage-controlled protocol.

## Approach

Five classical regressors, five neural architectures and the CAPTN model were trained on FD001–FD004 with one split, one feature pipeline and a model-selection rule frozen on validation data. Neural models on FD001 and FD004 were repeated over five seeds and compared with paired tests. Uncertainty was evaluated on the official test engines. Details: `methodology.md`.

## Key results

Official test RMSE (cycles); full tables in `results.md`.

| model | FD001 | FD002 | FD003 | FD004 |
|---|---|---|---|---|
| Gradient boosting | 13.51 | 26.53 | 14.46 | 26.77 |
| GRU | 15.56 | 27.07 | 14.19 | 26.63 |
| CAPTN ensemble (M = 5) | 17.52 | 27.23 | 19.10 | 27.89 |
| Validation-selected system | 15.46 | 27.23 | 19.10 | 26.67 |

1. **Accuracy.** Gradient boosting is best on FD001 and FD002, the GRU on FD003 and FD004. CAPTN is not best on any subset.
2. **Seeds.** On FD001 and FD004, CAPTN is worse than the GRU by 3.11 and 1.67 cycles (paired, Holm-adjusted p ≤ 0.018).
3. **Ablation.** The GRU is the only clearly useful CAPTN component. Removing the dilated blocks or the uncertainty head, or lengthening the window, lowers validation error.
4. **Preprocessing.** Operating-condition normalisation lowers probe error by about 18–23% on FD002 and FD004; removing the RUL cap raises it sharply.
5. **Uncertainty.** Ensemble 90% intervals reach 0.89 coverage on FD001 and 0.73–0.83 elsewhere. Conformal recalibration raises coverage on FD003 and FD004 but not to nominal. Predicted sigma does not respond to sensor noise or unseen regimes.
6. **Abstention.** Keeping the 50% of engines with the lowest predicted sigma lowers RMSE on all four subsets (FD001 17.52 to 14.46, FD002 27.23 to 16.77, FD003 19.10 to 17.70, FD004 27.89 to 18.67).

## Conclusions

- On this benchmark, simple models match or beat the proposed network, and protocol choices matter more than architecture.
- The ensemble's uncertainty is more useful for ranking engines than for interval coverage.
- Calibration should be checked on data representative of the deployment fleet before intervals are used.

## Limitations

See `limitations.md`. The main ones are simulated data, a small validation set and few seeds for the classical baselines.

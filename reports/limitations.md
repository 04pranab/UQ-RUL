# Limitations

- **Simulated data.** C-MAPSS is simulated. Results say nothing certain about real fleets, and cross-subset transfer is a stress test between differently simulated populations.
- **Validation noise.** Each subset has roughly 20–50 validation engines. Cut windows from one engine are correlated, and choosing among many configurations on this set is optimistic.
- **Seeds.** Statistics use five seeds (three for ablations) and cover the neural models on FD001 and FD004 only. Classical baselines are single runs. With five seeds the smallest attainable Wilcoxon p-value is 0.0625.
- **Tuning.** Tuning was one-factor-at-a-time and on FD001 for the GRU and TCN only. The other baselines used default settings.
- **Probes.** Preprocessing probes use gradient boosting on summary features; their verdicts need not transfer to neural networks and were only partly re-tested.
- **Capped target.** Predictions and intervals above the cap are not meaningful; official test references can exceed the cap.
- **Uncertainty.** Gaussian assumption; ensemble members share one architecture and differ only by seed; one scaling factor per subset. Conformal calibration used 20–52 correlated validation engines, so coverage guarantees do not hold exactly. Abstention was assessed on a single ensemble.
- **Robustness tests.** Sensor-noise, regime hold-out and transfer experiments use single (seed 0) models on validation windows.
- **Interpretability.** Attention weights, permutation importance and saliency describe model behaviour, not physical causality; correlated sensors share importance.
- **Literature comparison.** Published C-MAPSS results were not reproduced; protocols differ.

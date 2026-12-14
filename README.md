# UQ-RUL

Uncertainty-aware remaining useful life (RUL) prediction on the NASA C-MAPSS turbofan data (FD001–FD004). The project compares classical and temporal deep-learning models under a leakage-controlled protocol, evaluates a probabilistic condition-aware network (CAPTN) with ensemble uncertainty, and analyses calibration, conformal recalibration, abstention and robustness.

## Summary of findings

- Gradient boosting (FD001, FD002) and a GRU (FD003, FD004) give the lowest official test RMSE. CAPTN does not outperform them.
- Over five seeds, CAPTN is significantly worse than a GRU on FD001 and FD004. The frozen validation rule selects the GRU on FD001 and FD004.
- Operating-condition normalisation and the RUL cap affect accuracy more than architecture.
- Ensemble 90% intervals reach nominal coverage only on FD001. Split-conformal recalibration narrows but does not close the gap on FD002–FD004.
- Withholding the 50% of engines with the highest predicted uncertainty lowers RMSE on the remainder on all four subsets.

Numbers are in `reports/results.md`.

## Repository layout

| Path | Content |
|---|---|
| `config.yaml` | Seeds, hyper-parameters and paths |
| `data/` | Raw C-MAPSS files, processed data and metadata |
| `notebooks/` | Notebooks 00–12 (see below) |
| `scripts/conformal_analysis.py` | Conformal recalibration and abstention analysis |
| `artifacts/` | Figures, tables, models, predictions, metrics, logs, metadata |
| `reports/` | `final_report.md`, `methodology.md`, `results.md`, `limitations.md` |
| `latex/` | Manuscript source |

## Notebooks

| No. | Notebook |
|---|---|
| 00 | Project setup |
| 01 | Dataset inspection |
| 02 | Exploratory data analysis |
| 03 | Preprocessing and feature engineering |
| 04 | Classical baselines |
| 05 | Temporal deep-learning baselines |
| 06 | CAPTN |
| 07 | Uncertainty estimation |
| 08 | Ablation studies |
| 09 | Robustness and generalisation |
| 10 | Final evaluation on the official test engines |
| 11 | Statistical analysis |
| 12 | Visualisation and interpretability |

Each notebook starts from a fresh kernel and depends on earlier notebooks only through files in `artifacts/` and `data/`. Shared utilities are a bootstrap cell repeated in each notebook (canonical copy in `00_project_setup.ipynb`).

## Reproduction

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt     # install a CUDA build of torch matching the driver
cd notebooks && jupyter lab         # run 00 to 12 in order
cd .. && python scripts/conformal_analysis.py
```

- Raw data: C-MAPSS (NASA Prognostics Data Repository) is in `data/raw/`. To use another copy, set `UQRUL_ZIP` to the path of `CMAPSSData.zip`.
- Quick run: set `quick: true` in `config.yaml` (3 epochs, 2 seeds), run 05–12, then reset it to `false` and delete `artifacts/models/*.pt`, `artifacts/experiment_logs/registry.jsonl` and `artifacts/experiment_logs/history/`.
- Training is resumable: finished runs are reloaded from `artifacts/models/`.
- Model selection is frozen from validation results in notebook 10 (`artifacts/metadata/final_selection.json`) before any test prediction is evaluated.
- Changed results are not overwritten; earlier versions are kept in `artifacts/experiment_logs/versions/`.

## Data notes

- The dataset documentation lists the FD004 trajectory counts the other way round; the files contain 249 training and 248 test engines and the RUL file has 248 rows. The files were used as found.
- FD002 and FD004 have six operating regimes (silhouette analysis).
- A data-driven sensor-trend rule selects the same 14 sensors as the usual literature set in all four subsets.

## Citation and data

The dataset is public: A. Saxena, K. Goebel, D. Simon, N. Eklund, "Damage propagation modeling for aircraft engine run-to-failure simulation", PHM 2008.

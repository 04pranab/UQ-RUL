# UQ-RUL

**Uncertainty-aware remaining useful life (RUL) prediction for NASA C-MAPSS turbofan engines.**

UQ-RUL is a research benchmark comparing classical regression methods, temporal neural networks, and a condition-aware probabilistic model on the four NASA C-MAPSS subsets (FD001–FD004). It evaluates point-prediction accuracy, uncertainty estimation, calibration, conformal recalibration, selective prediction, ablations, and robustness.

[![Release](https://img.shields.io/badge/release-v1.0.0-blue)](https://github.com/04pranab/UQ-RUL/releases/tag/v1.0.0)
[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25185301.svg)](https://doi.org/10.5281/zenodo.25185301)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Research question

Do uncertainty-aware temporal neural networks improve turbofan RUL prediction over classical machine-learning and simpler neural baselines, and are their uncertainty estimates reliable under the evaluated conditions?

The proposed **Condition-Aware Probabilistic Temporal Network (CAPTN)** combines sensor attention, operating-condition information, multi-scale temporal convolutions, dilated residual blocks, a GRU, and probabilistic output heads.

## Main findings

The results do not support a general claim that a more complex uncertainty-aware model is more accurate.

- Gradient Boosting gives the lowest single-run official test RMSE on FD001 and FD002; GRU gives the lowest on FD003 and FD004.
- CAPTN does not achieve the lowest single-run test RMSE on any subset.
- In the five-seed comparisons on FD001 and FD004, the CAPTN NLL variant has higher test RMSE than GRU. The paired, Holm-adjusted t-test p-values are 0.0011 and 0.0178, respectively.
- Operating-condition normalisation substantially improves the gradient-boosting validation probe on multi-regime subsets FD002 and FD004.
- The combined ensemble uncertainty gives near-nominal 90% interval coverage on FD001, but under-covers on FD002–FD004. Conformal recalibration improves coverage on some subsets without consistently reaching the nominal level.
- Retaining the 50% of test engines with the lowest predicted uncertainty reduces RMSE on the retained subset for all four datasets. This is a selective-prediction result, not evidence that uncertainty is calibrated or that rejected engines are safe to ignore.

See [detailed results](reports/results.md) and [limitations](reports/limitations.md) for numerical evidence and qualifications.

## Repository contents

| Path | Purpose |
|---|---|
| config.yaml | Experiment configuration, seeds, training settings, and data paths |
| requirements.txt | Python dependencies; install a compatible PyTorch build |
| notebooks/ | Ordered notebooks 00–12 |
| data/metadata/ | Dataset metadata |
| data/processed/ | Processed-data location; generated data may need to be recreated |
| artifacts/figures/ | Figures used by the reports |
| artifacts/tables/ | Result tables and consolidated checks |
| artifacts/metrics/ | Evaluation metrics |
| artifacts/predictions/ | Prediction outputs |
| artifacts/metadata/ | Run and model-selection metadata |
| artifacts/experiment_logs/ | Experiment registry and logs |
| reports/ | Final report, methodology, detailed results, and limitations |

Raw C-MAPSS files and trained model checkpoints are not included. Model checkpoints and some regenerable outputs are excluded by .gitignore.

## Notebook workflow

Run the notebooks in numerical order, from 00 to 12:

| Notebook | Purpose |
|---|---|
| 00_project_setup.ipynb | Project setup and shared utilities |
| 01_dataset_inspection.ipynb | Dataset structure and integrity inspection |
| 02_exploratory_data_analysis.ipynb | Exploratory data analysis |
| 03_preprocessing_and_feature_engineering.ipynb | Preprocessing and feature engineering |
| 04_baseline_models.ipynb | Classical baseline models |
| 05_temporal_deep_learning_models.ipynb | Temporal neural baselines |
| 06_proposed_model.ipynb | CAPTN |
| 07_uncertainty_estimation.ipynb | Predictive uncertainty and calibration |
| 08_ablation_studies.ipynb | Ablation experiments |
| 09_robustness_and_generalization.ipynb | Robustness and transfer experiments |
| 10_final_evaluation.ipynb | Official test-engine evaluation |
| 11_statistical_analysis.ipynb | Statistical comparisons |
| 12_visualization_and_interpretability.ipynb | Visualisation and interpretability |

The notebooks share generated files through data/ and artifacts/. Start with a clean environment and execute the sequence in order; later notebooks may depend on outputs generated earlier.

## Installation

Python 3.10 or newer is recommended. Install a PyTorch build compatible with your operating system and hardware using the [official PyTorch installation selector](https://pytorch.org/get-started/locally/).

```bash
git clone https://github.com/04pranab/UQ-RUL.git
cd UQ-RUL

python -m venv .venv
source .venv/bin/activate

# Install the PyTorch build appropriate for your machine first.
pip install -r requirements.txt

jupyter lab
```

On Windows PowerShell, activate the environment with:\n\n```powershell\n.\\.venv\\Scripts\\Activate.ps1\n```

## Dataset setup

The experiments use the **NASA C-MAPSS turbofan engine degradation simulation dataset**. Raw data are not redistributed in this repository. Obtain the dataset from the [NASA Prognostics Center of Excellence Data Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) and follow its applicable terms.

The committed configuration expects the C-MAPSS text files under:

```
data/raw/CMAPSSData/
```

Create the directory and place the downloaded files there:

```bash
mkdir -p data/raw/CMAPSSData
```

Do not commit raw data unless redistribution is explicitly permitted. The repository excludes data/raw/ through .gitignore.

## Reproducing the experiments

1. Install the dependencies and configure PyTorch for your machine.
2. Obtain C-MAPSS and place its files in data/raw/CMAPSSData/.
3. Review config.yaml. The committed configuration uses quick: false, all four subsets, an RUL cap of 125 cycles, and a default input window of 30 cycles.
4. Launch JupyterLab from the repository root and execute notebooks 00–12 in order.
5. Consult [methodology.md](reports/methodology.md) for the protocol and [results.md](reports/results.md) for recorded outputs.

The full configuration is computationally demanding, particularly for neural ensembles and repeated-seed experiments. Runtime depends on hardware, software versions, and available memory. Re-running on a different environment may produce numerical differences.

## Evaluation protocol at a glance

- Training and validation are split by engine, not by overlapping windows.
- Preprocessing components are fitted using training engines only.
- Validation data are used for model selection and calibration procedures described in the methodology.
- Official test references are accessed after model selection is frozen.
- Official test evaluation produces one prediction per test engine, at its final observed cycle.

## Reports

- [Final report](reports/final_report.md): study overview and conclusions.
- [Methodology](reports/methodology.md): data protocol, models, training, uncertainty, and statistics.
- [Results](reports/results.md): detailed quantitative results.
- [Limitations](reports/limitations.md): scope and threats to validity.

## Citation

Please cite the **specific version** of UQ-RUL that you used. The preferred citation metadata are maintained in [CITATION.cff](CITATION.cff), which GitHub reads to generate citation formats. The author identifier is [Om Pranab Mohanty, ORCID 0009-0002-1773-971X](https://orcid.org/0009-0002-1773-971X).

### Recommended software citation

Mohanty, O. P. (2026). *UQ-RUL: Uncertainty-Aware Remaining Useful Life Prediction on NASA C-MAPSS*. Zenodo. https://doi.org/10.5281/zenodo.25185301

### BibTeX

```bibtex
@software{mohanty_uq_rul_2026,
  author       = {Mohanty, Om Pranab},
  title        = {{UQ-RUL}: Uncertainty-Aware Remaining Useful Life Prediction on {NASA} {C-MAPSS}},
  year         = {2026},
  version      = {1.0.0},
  date         = {2026-12-14},
  doi          = {10.5281/zenodo.25185301},
  url          = {https://doi.org/10.5281/zenodo.25185301},
  license      = {MIT},
  author_orcid = {https://orcid.org/0009-0002-1773-971X},
  type         = {Computer software}
}
```

### DOI and archived citation

The archived software record is available on [Zenodo](https://zenodo.org/records/25185301) with DOI [10.5281/zenodo.25185301](https://doi.org/10.5281/zenodo.25185301). Use this DOI when citing the archived record. The GitHub repository remains the development home and source-code location.

For work that depends on a particular software snapshot, cite the exact Zenodo version record used. Zenodo assigns distinct DOIs to individual versions and a concept DOI to the version series; use the identifier displayed on the record that you actually consulted. If you use the moving default branch, also include the access date and commit hash in your methods or software references.

## Scope and license

This benchmark studies simulated C-MAPSS trajectories. It does not establish performance on operational aircraft engines or certify a predictive-maintenance system for deployment. Interpret the findings alongside the limitations documented in [reports/limitations.md](reports/limitations.md).

The repository is released under the [MIT License](LICENSE). This license does not override the terms applicable to the separately obtained NASA C-MAPSS dataset.

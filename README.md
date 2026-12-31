# scm-concrete-xai
# Explainable Mix Redesign for Concrete with Supplementary Cementitious Materials

Reproducible research repository accompanying the ISCITY'27 submission on **Explainable Artificial Intelligence for Mix Redesign of Concrete with Supplementary Cementitious Materials Under Strength and Chloride Constraints**.

## Repository Layout

```text
scm-concrete-xai/
├── artifacts/
│   ├── counterfactuals/
│   ├── fca_rules/
│   ├── models/
│   └── shap/
├── data/
│   ├── processed/
│   └── raw/
├── results/
│   ├── counterfactual_plausibility_summary.csv
│   ├── xai_benchmark_table.csv
│   └── ...
├── src/
│   ├── 01_prepare_data.py
│   ├── 02_cross_validation.py
│   ├── 03_shap_coherence.py
│   ├── 04_fca_counterfactuals.py
│   └── 05_benchmark_xai.py
└── README.md

## Pipeline Overview

The workflow is organized as a sequential five-stage audit pipeline so that feature construction, leakage-free validation, interpretability checks, and redesign search can be rerun independently without overwriting raw inputs.

1. **Data preparation (`src/01_prepare_data.py`)**: builds physics-based descriptors, cementing efficiency factors ($k$-values), and embodied $\mathrm{CO}_2$ factors ($\mathrm{EF}_i$) from `data/raw/` into `data/processed/`.
2. **Study-grouped validation (`src/02_cross_validation.py`)**: runs 5-fold `GroupKFold` cross-validation (1,456 strength observations across 137 studies; 204 28-day chloride observations across 21 studies) and saves models under `artifacts/models/`.
3. **Physical consistency audit (`src/03_shap_coherence.py`)**: computes SHAP directional checks and exports artifacts to `artifacts/shap/`.
4. **FCA & counterfactuals (`src/04_fca_counterfactuals.py`)**: extracts concept rules (`artifacts/fca_rules/`) and constrained low-carbon redesigns (`artifacts/counterfactuals/`, `results/counterfactual_plausibility_summary.csv`).
5. **XAI benchmark (`src/05_benchmark_xai.py`)**: compares PI-SHAP-FCA, CART, and LIME on fidelity, coverage, rule complexity, and runtime (`results/xai_benchmark_table.csv`).

Each stage consumes the outputs of the previous one and fixes study-level grouping so evaluation metrics remain comparable across models and rule extractors.

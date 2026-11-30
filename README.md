# Coumarin-Bis(indolyl)methane Inhibitors of α-Amylase and α-Glucosidase

### Structure–Activity Relationships and Machine-Learning-Guided Insights

## Project Overview

This repository contains the computational workflow for quantitative structure–activity relationship (QSAR) modeling and machine learning-based analysis of Coumarin-Bis(indolyl)methane derivatives investigated as potential α-glucosidase inhibitors.

The project integrates molecular representation, cheminformatics, molecular descriptor calculation, feature engineering, and supervised machine learning to investigate relationships between molecular structures and biological activity.

The primary objective is to develop interpretable and reproducible QSAR models, evaluate their predictive performance, and explore the molecular features influencing biological activity.

## Research Objectives

- Curate and standardize experimental biological activity datasets.

- Generate molecular descriptors and fingerprints using RDKit.

- Investigate structure–activity relationships.

- Develop machine learning-based QSAR regression models.

- Evaluate model robustness and predictive performance.

- Investigate applicability domain and molecular feature importance.

## Initial source audit

- ChEMBL export: 106 records and 48 columns.
- Target ID in the export: CHEMBL4357 (Alpha-glucosidase MAL62).
- Assay organism in the export: *Saccharomyces cerevisiae*.
- Endpoint types present: IC50, logIC50, Ki, Inhibition, and Activity.
- The existing notebook reports 44 logIC50 records and 16 retained conventional IC50 observations.
- These are 60 activity observations representing 58 unique ChEMBL molecules before downstream structure/QSAR filtering.
- The external workbook contains 13 compounds: K1–K6, K1I–K6I, and Indole.

These counts describe the supplied files and the saved notebook outputs. They are not a claim that the model is validated.
Endpoint conventions, duplicate handling, assay comparability, structure standardization, and all model metrics must be
reproduced from a clean kernel before publication.

## Repository layout

```text
coumarin-qsar-ml/
├── data/
│   ├── raw/                 # local-only source datasets (git-ignored)
│   └── processed/
├── notebooks/
│   ├── archive/             # unchanged original notebook
│   └── 01_data_source_audit.ipynb
├── src/                     # reusable Python modules (to be added)
├── results/
│   ├── figures/
│   └── metrics/
├── reports/
│   └── initial_data_audit.md
├── requirements.txt
├── .gitignore
└── LICENSE                  # add only after choosing a license
```

## Environment

Recommended: Python 3.10 or 3.11 in a dedicated environment.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

## Scientific and reproducibility policy

1. Preserve raw observations and original source metadata.
2. Do not mix IC50, Ki, percentage inhibition, and qualitative Activity records as if they were the same endpoint.
3. Record unit conversions and the exact pIC50 convention used.
4. Keep the 13 synthesized compounds as an independent external set; never use them for training or hyperparameter selection.
5. Report training, cross-validation, and external-test performance separately.
6. Include applicability-domain and uncertainty limitations.
7. Re-run notebooks from a clean kernel and verify outputs before release.

## Current limitation

The original notebook contains saved results and extensive analysis, but its outputs alone do not establish reproducibility.
The next phase is to reconstruct the data curation and modeling pipeline from the raw files, validate every transformation,
and then split the original workflow into focused notebooks.

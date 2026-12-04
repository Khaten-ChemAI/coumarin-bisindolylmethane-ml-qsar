# Data Directory

This directory contains the source datasets and processed data used in the coumarin-bis(indolyl)methane QSAR and machine-learning project.

## 1. Directory Structure

```text
data/
├── raw/
│   ├── CHEMBL4357_RAW.csv
│   └── Synthesized Compounds For Anti-Diabetic.xlsx
│
├── processed/
│   ├── curated_IC50_provisional.csv
│   ├── excluded_IC50_records.csv
│   └── IC50_records_for_review.csv
│
└── README.md
```

The files listed above describe the datasets used or generated during data curation. Additional intermediate files may be generated as the workflow develops.

## 2. Raw Datasets

### 2.1 ChEMBL Bioactivity Dataset

**File:** `CHEMBL4357_RAW.csv`

- Source: ChEMBL database
- Target identifier: CHEMBL4357
- Target: Alpha-glucosidase (MAL62)
- Organism: *Saccharomyces cerevisiae*
- Original export: 106 activity records and 48 columns
- Activity endpoints include IC50, logIC50, Ki, inhibition and activity records.

The original export is retained as the source dataset. Activity-record selection, endpoint harmonization, unit conversion and pIC50 preparation are performed in the data-curation notebook before QSAR modelling.

### 2.2 Synthesized and Reference Compounds

**File:** `Synthesized Compounds For Anti-Diabetic.xlsx`

This dataset contains 13 synthesized and reference compounds used for independent external evaluation.

The dataset includes coumarin derivatives, coumarin-indole hybrids and an indole reference compound.

These compounds are maintained separately from the ChEMBL development dataset and are not used for model training or hyperparameter selection.

## 3. Processed Datasets

The `processed/` directory contains intermediate datasets generated during activity-record curation and quality assessment.

| File | Description |
|---|---|
| `curated_IC50_provisional.csv` | IC50 records retained for further curation and review |
| `excluded_IC50_records.csv` | Records excluded during the curation process |
| `IC50_records_for_review.csv` | Records requiring additional verification |

These files document intermediate curation decisions. The final model-development dataset is generated in the QSAR workflow.

## 4. Dataset Preparation

The data preparation workflow includes:

1. Inspection of the original ChEMBL activity export.
2. Identification and selection of relevant biological activity records.
3. Assessment of activity endpoints and measurement relationships.
4. Harmonization of IC50 values and conversion to pIC50 where appropriate.
5. Review of duplicated molecular records and activity observations.
6. Molecular structure standardization and validation.
7. Preparation of the development dataset and independent external test dataset.

The final development dataset contains 58 unique molecules. The independent synthesized/reference dataset contains 13 compounds.

## 5. Data Separation and Model Evaluation

The ChEMBL-derived dataset is used for model development and internal validation.

The 13 synthesized/reference compounds are maintained as an independent external test set. They are not included in model training, internal splitting or hyperparameter selection.

This separation is maintained to reduce information leakage and preserve the independence of external evaluation.

## 6. Data Availability and Access

The raw and processed datasets may contain unpublished experimental information and research-specific data.

- Source datasets are retained locally in the project directory.
- Raw and processed data files are excluded from Git tracking by default.
- Access to unpublished synthesized-compound data should be restricted to authorized research collaborators.
- Data redistribution or public release should be undertaken only after checking applicable source terms, permissions and research-group approval.

The repository may contain this README and the analysis code without distributing the underlying experimental datasets.

## 7. Reproducibility

To reproduce the data-curation and QSAR workflow, users must obtain the relevant source datasets and place them in the expected directory structure.

The computational workflow is documented in:

- `notebooks/01_data_source_audit.ipynb`
- `notebooks/02_data_curation.ipynb`

The required Python environment and package dependencies are documented in the repository's `requirements.txt`.

## 8. Scope and Limitations

The currently reconstructed and audited modelling workflow focuses on alpha-glucosidase activity.

The alpha-amylase modelling workflow will be documented separately when its corresponding curated dataset and analysis are incorporated.

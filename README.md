# Coumarin-Bis(indolyl)methane Inhibitors of α-Amylase and α-Glucosidase

### Structure-Activity Relationships and Machine-Learning-Guided Insights

![Project Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![RDKit](https://img.shields.io/badge/Cheminformatics-RDKit-green)
![Machine Learning](https://img.shields.io/badge/Domain-Machine%20Learning-purple)

## 1. Project Overview

This repository contains the cheminformatics and machine learning workflow developed to investigate the structure–activity relationships of Coumarin-Bis(indolyl)methane derivatives as potential α-amylase and α-glucosidase inhibitors.

The project integrates molecular structure representation, molecular descriptor calculation, feature engineering, and supervised machine learning techniques to explore relationships between chemical structures and biological activity.

The primary goal is to develop interpretable and reproducible quantitative structure-activity relationship (QSAR) models, evaluate their predictive performance, and identify molecular features associated with biological activity.

## 2. Research Objectives

- Curate and preprocess experimental biological activity datasets.
- Standardize molecular structures and chemical representations.
- Generate molecular descriptors and fingerprints using RDKit.
- Investigate molecular similarities and structure-activity relationships.
- Develop machine learning-based QSAR regression models.
- Evaluate model robustness and predictive performance.
- Investigate molecular feature importance and applicability domain.
- Explore machine-learning-guided insights for inhibitor design.

## 3. Computational Workflow

The overall computational workflow consists of the following stages:

1. Biological activity data collection and curation.
2. Molecular structure standardization and quality control.
3. Molecular descriptor and fingerprint generation.
4. Exploratory data analysis and molecular similarity analysis.
5. Feature engineering and selection.
6. QSAR model development.
7. Model validation and performance evaluation.
8. Molecular interpretation and applicability-domain assessment.

## 4. Dataset Description

### ChEMBL Bioactivity Dataset

The initial bioactivity dataset was retrieved from ChEMBL.

- Target ChEMBL ID: CHEMBL4357
- Target: Alpha-glucosidase MAL62
- Organism: *Saccharomyces cerevisiae*
- Biological activity endpoint: IC50 / logIC50

The raw ChEMBL export contains multiple activity records and endpoint types. Data curation and endpoint harmonization are performed before QSAR model development.

### Synthesized Compounds Dataset

An independent dataset containing 13 synthesized and reference compounds is included in the original research workflow.

This dataset comprises Coumarin derivatives, Coumarin-Indole hybrids, and an indole reference compound.

The synthesized compounds are intended for independent model evaluation, subject to verification of molecular structures, activity units, and endpoint comparability.

**Note:** The currently reconstructed and audited dataset focuses on alpha-glucosidase. The alpha-amylase modeling workflow will be documented when its corresponding curated dataset and analysis are incorporated.

## 5. Molecular Representation and Descriptor Generation

RDKit is used for molecular structure processing and cheminformatics calculations.

The molecular representation workflow includes:

- SMILES parsing and molecular validation.
- Molecular structure standardization.
- Molecular descriptor calculation.
- Morgan fingerprint generation.
- Molecular similarity analysis using Tanimoto coefficients.
- Principal Component Analysis (PCA) for molecular space visualization.

## 6. QSAR and Machine Learning

The machine learning workflow focuses on regression-based prediction of biological activity.

The models and methods evaluated will be documented according to their actual implementation, including:

- Random Forest Regression.
- Support Vector Regression.
- Other regression algorithms where implemented and justified.

Model development includes data preprocessing, feature selection, hyperparameter optimization, and reproducible training procedures.

## 7. Model Validation and Evaluation

Model performance and robustness are assessed using appropriate validation strategies.

The validation framework includes:

- Training and test-set evaluation.
- Cross-validation.
- Nested cross-validation.
- External validation using independent compounds.
- Y-randomization testing.
- Applicability-domain analysis.

Model performance will be reported using appropriate statistical parameters, including:

- Coefficient of determination (R²).
- Root Mean Square Error (RMSE).
- Mean Absolute Error (MAE).

Validation results will be reported separately to distinguish internal model performance from external predictive capability.

## 8. Computational Tools and Technologies

| Tool / Library | Application |
|---|---|
| Python | Computational programming |
| RDKit | Cheminformatics and molecular descriptors |
| Pandas | Dataset processing |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning and model validation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive computational workflow |

## 9. Repository Structure

```text
coumarin-bisindolylmethane-ml-qsar/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── archive/
│   ├── 01_data_source_audit.ipynb
│   ├── 02_structure_standardization.ipynb
│   ├── 03_descriptor_generation.ipynb
│   ├── 04_qsar_modeling.ipynb
│   ├── 05_model_validation.ipynb
│   ├── 06_model_interpretation.ipynb
│   └── 07_publication_results.ipynb
│
├── src/
│
├── results/
│   ├── figures/
│   └── metrics/
│
├── reports/
│   └── initial_data_audit.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

## 10. Installation and Environment Setup

Clone the repository:

```bash
git clone https://github.com/Khaten-ChemAI/coumarin-bisindolylmethane-ml-qsar.git

cd coumarin-bisindolylmethane-ml-qsar
```

Create a Python environment:

```bash
conda create -n coumarin-qsar python=3.11 -y

conda activate coumarin-qsar
```

Install the required packages:

```bash
pip install -r requirements.txt
```

For RDKit, if needed:

```bash
conda install -c conda-forge rdkit
```

Launch Jupyter:

```bash
jupyter lab
```

## 11. Project Status

**Current stage: Data audit and QSAR workflow reconstruction.**

The initial ChEMBL data audit and original Jupyter workflow have been archived. The computational pipeline is being reorganized into reproducible notebooks.

Further model validation, molecular interpretation, and publication-ready results will be incorporated as the workflow progresses.

## 12. Scientific Reproducibility

This project emphasizes:

- Transparent data curation.
- Reproducible computational procedures.
- Appropriate endpoint harmonization.
- Independent model validation.
- Honest reporting of predictive limitations.
- Scientifically interpretable QSAR models.

## 13. Acknowledgements and References

The computational workflow utilizes publicly available cheminformatics and machine learning resources, including ChEMBL, RDKit, and Scikit-learn.

Relevant literature, database references, and software citations will be added as the project is finalized.

---

## Authors and Affiliations

**Khatendra T. Reang**¹, **Saurav D. Sattarker**², **Delicia Avilla Barretto**², **Katharigatta N. Venugopala**³˒⁴˒*, **Susanta K. Nayak**¹˒*

### Affiliations

¹ Department of Chemistry, Visvesvaraya National Institute of Technology (VNIT), Nagpur 440010, Maharashtra, India.

² School of Chemical Sciences, Goa University, Taleigao plateau, Panaji, 403206, Goa, India.

³ Department of Pharmaceutical Sciences, College of Clinical Pharmacy, King Faisal University, Al-Asha 31982, Kingdom of Saudi Arabia.

⁴ Department of Biotechnology and Food Science, Faculty of Applied Sciences, Durban University of Technology, Durban 4000, South Africa.

*Corresponding authors (as indicated in the manuscript).

### Acknowledgenment

### References

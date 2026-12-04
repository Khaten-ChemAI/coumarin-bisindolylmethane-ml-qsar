# Coumarin-Bis(indolyl)methane QSAR and Machine Learning

A cheminformatics and quantitative structure–activity relationship (QSAR)
workflow for investigating alpha-glucosidase activity of coumarin-related
compounds, including coumarin-bis(indolyl)methane derivatives.

## Project status

The main data-curation and QSAR analysis workflow is implemented in
`notebooks/02_data_curation.ipynb`. The notebook includes molecular
descriptor generation and filtering, Random Forest modelling, internal
validation, independent external evaluation, applicability-domain analysis,
Y-randomization, diagnostics, and manuscript-oriented outputs.

The notebook contains saved execution outputs. A clean-kernel rerun from
the original source data should still be performed before claiming complete
end-to-end reproducibility.

## Dataset and data availability

The analysis uses a ChEMBL activity export associated with target
CHEMBL4357 and a separate set of 13 synthesized/reference compounds.

The source datasets are kept locally and are excluded from Git by
`.gitignore`. They are not redistributed in this repository. Users wishing
to reproduce the analysis must obtain the relevant source data and confirm
that they have permission to use it.

The synthesized compounds are treated as an independent external test set,
not as part of model training or hyperparameter selection.

## Workflow

The main notebook covers:

1. Source-data audit and activity-record curation.
2. Endpoint harmonization and pIC50 preparation.
3. Molecular structure standardization.
4. Molecular descriptor calculation and filtering.
5. Development and independent external dataset preparation.
6. Random Forest QSAR modelling.
7. Training, cross-validation, and external-test evaluation.
8. Applicability-domain assessment.
9. Residual diagnostics and descriptor-importance analysis.
10. Y-randomization and final reporting outputs.

## Model and validation

The saved final model is a Random Forest regressor. Its recorded
configuration includes 200 trees, `max_features=0.7`, and
`random_state=42`.

The current saved results show a substantial difference between training
fit and validation performance. In particular, the external test-set
R² is negative. This indicates limited predictive generalization to the
independent synthesized-compound set.

The model should therefore be interpreted as exploratory. The results
should not be presented as evidence of a validated predictive model.

Applicability-domain and Y-randomization analyses are included as
additional validation diagnostics. Their limitations, including the small
external test set, should be considered when interpreting the results.

## Repository structure

```text
coumarin-qsar-ml/
├── data/
│   ├── raw/                 # Local source data; excluded from Git
│   └── processed/           # Local processed data; excluded from Git
├── notebooks/
│   ├── 01_data_source_audit.ipynb
│   ├── 01_raw_audit.ipynb
│   ├── 02_data_curation.ipynb
│   └── archive/
├── results/
│   ├── figures/
│   ├── tables/
│   ├── models/
│   └── diagnostics/
├── reports/
├── src/
├── README.md
├── requirements.txt
└── .gitignore



---

## Authors and Affiliations

**Khatendra T. Reang¹, Saurav D. Sattarker², Delicia Avilla Barretto², Katharigatta N. Venugopala³˒⁴, Susanta K. Nayak¹***

### Affiliations

¹ Department of Chemistry, Visvesvaraya National Institute of Technology (VNIT), Nagpur 440010, Maharashtra, India.

² School of Chemical Sciences, Goa University, Taleigao plateau, Panaji 403206, Goa, India.

³ Department of Pharmaceutical Sciences, College of Clinical Pharmacy, King Faisal University, Al-Asha 31982, Kingdom of Saudi Arabia.

⁴ Department of Biotechnology and Food Science, Faculty of Applied Sciences, Durban University of Technology, Durban 4000, South Africa.

*Corresponding author: Susanta K. Nayak.


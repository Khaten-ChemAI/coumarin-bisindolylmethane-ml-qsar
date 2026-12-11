# Coumarin-Bis(indolyl)methane QSAR and Machine Learning

A cheminformatics and quantitative structure–activity relationship (QSAR) workflow for investigating α-glucosidase activity of coumarin-related compounds, including coumarin-bis(indolyl)methane derivatives.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25051376.svg)](https://doi.org/10.5281/zenodo.25051376)

## Project status

The main data-curation and QSAR analysis workflow is implemented in `notebooks/02_data_curation.ipynb`. The notebook includes molecular descriptor generation and filtering, Random Forest modelling, internal validation, independent external evaluation, applicability-domain analysis, Y-randomization, diagnostics, and manuscript-oriented outputs.

The notebook contains saved execution outputs. A clean-kernel rerun from the original source data should still be performed before claiming complete end-to-end reproducibility.

## Dataset and data availability

The analysis uses a ChEMBL activity export associated with target CHEMBL4357 and a separate set of 13 synthesized/reference compounds.

The source datasets are kept locally and are excluded from Git by `.gitignore`. They are not redistributed in this repository. Users wishing to reproduce the analysis must obtain the relevant source data and confirm that they have permission to use it.

The synthesized compounds are treated as an independent external test set, not as part of model training or hyperparameter selection.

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

The saved final model is a Random Forest regressor. Its recorded configuration includes 200 trees, `max_features=0.7`, and `random_state=42`.

The current saved results show a substantial difference between training fit and validation performance. In particular, the external test-set R² is negative. This indicates limited predictive generalization to the independent synthesized-compound set.

The model should therefore be interpreted as exploratory. The results should not be presented as evidence of a validated predictive model.

Applicability-domain and Y-randomization analyses are included as additional validation diagnostics. Their limitations, including the small external test set, should be considered when interpreting the results.

## Repository structure

```text
coumarin-bisindolylmethane-ml-qsar/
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
```

## Software and computational tools

The workflow is implemented in Python and uses cheminformatics and machine-learning tools, including RDKit and scikit-learn. The exact package versions used for a particular run should be taken from the environment or dependency files associated with that run.

## Authors and affiliations

**Khatendra T. Reang**<sup>1</sup>, **Saurav D. Sattarker**<sup>2</sup>, **Delicia Avilla Barretto**<sup>2</sup>, **Katharigatta N. Venugopala**<sup>3,4</sup>,\*</sup> and **Susanta K. Nayak**<sup>1,\*</sup>

<sup>1</sup> Department of Chemistry, Visvesvaraya National Institute of Technology (VNIT), Nagpur 440010, Maharashtra, India.

<sup>2</sup> School of Chemical Sciences, Goa University, Taleigao Plateau, Panaji 403206, Goa, India.

<sup>3</sup> Department of Pharmaceutical Sciences, College of Clinical Pharmacy, King Faisal University, Al-Ahsa 31982, Kingdom of Saudi Arabia.

<sup>4</sup> Department of Biotechnology and Food Science, Faculty of Applied Sciences, Durban University of Technology, Durban 4000, South Africa.

<sup>\*</sup> Corresponding author: Katharigatta N. Venugopala and Susanta K. Nayak.

## Data and code availability

The source datasets used in this analysis are not redistributed in this repository. Access to the underlying experimental data should be obtained from the relevant data owners and is subject to applicable permissions.

The computational workflow, Jupyter notebooks, selected analysis outputs, and documentation are archived in Zenodo:

**Version 1.0.0 DOI:** [https://doi.org/10.5281/zenodo.25051376](https://doi.org/10.5281/zenodo.25051376)

**GitHub repository:** [https://github.com/Khaten-ChemAI/coumarin-bisindolylmethane-ml-qsar](https://github.com/Khaten-ChemAI/coumarin-bisindolylmethane-ml-qsar)

## Acknowledgements

Acknowledgements and funding information should be added here using the wording approved for the associated manuscript. Funding bodies, grant numbers, facilities, and individuals should be named only where applicable and with permission where required.

## References

1. Gaulton, A.; Hersey, A.; Nowotka, M.; Bento, A. P.; Chambers, J.; Mendez, D.; Mutowo, P.; Atkinson, F.; Bellis, L. J.; Cibrián-Uhalte, E.; et al. The ChEMBL database in 2017. *Nucleic Acids Research* **2017**, *45* (D1), D945–D954. https://doi.org/10.1093/nar/gkw1074.

2. Landrum, G.; Tosco, P.; Kelly, B.; Rodriguez, R.; Cosgrove, D.; Vianello, R.; Gedeck, P.; Jones, G.; Kawashima, E.; Schneider, N.; Probst, D. *RDKit: Open-Source Cheminformatics*. https://www.rdkit.org. Software record: https://doi.org/10.5281/zenodo.591637. Please cite the specific RDKit version used in the analysis where available.

3. Pedregosa, F.; Varoquaux, G.; Gramfort, A.; Michel, V.; Thirion, B.; Grisel, O.; Blondel, M.; Prettenhofer, P.; Weiss, R.; Dubourg, V.; et al. Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research* **2011**, *12*, 2825–2830. https://jmlr.org/papers/v12/pedregosa11a.html.

4. OECD. *Guidance Document on the Validation of (Quantitative) Structure-Activity Relationship [(Q)SAR] Models*. OECD Series on Testing and Assessment, No. 69; OECD Publishing: Paris, 2007. https://doi.org/10.1787/9789264085442-en.

5. Tropsha, A. Best Practices for QSAR Model Development, Validation, and Exploitation. *Molecular Informatics* **2010**, *29* (6–7), 476–488. https://doi.org/10.1002/minf.201000061.

6. Gramatica, P. Principles of QSAR Models Validation: Internal and External. *QSAR & Combinatorial Science* **2007**, *26* (5), 694–701. https://doi.org/10.1002/qsar.200610151.

7. Bento, A. P.; Hersey, A.; Félix, E.; Landrum, G.; Gaulton, A.; Atkinson, F.; Bellis, L. J.; De Veij, M.; Leach, A. R. An Open Source Chemical Structure Curation Pipeline Using RDKit. *Journal of Cheminformatics* **2020**, *12*, 51. https://doi.org/10.1186/s13321-020-00456-1.

## License

The repository license should be specified here and should match the licence selected for the GitHub repository and the archived Zenodo record. Do not assume that the software licence grants permission to redistribute third-party or unpublished experimental datasets.

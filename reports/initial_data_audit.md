# Initial Data Audit

## Files inspected

1. `CHEMBL4357_RAW.csv`
2. `Synthesized Compounds For Anti-Diabetic(1).xlsx`
3. `01_raw_audit.ipynb` (original saved workflow)

## ChEMBL export

- Shape: 106 rows × 48 columns.
- Target ChEMBL ID: CHEMBL4357.
- Target name in export: Alpha-glucosidase MAL62.
- Assay organism: *Saccharomyces cerevisiae*.
- Endpoint counts: 35 IC50, 44 logIC50, 7 Ki, 14 Inhibition, 6 Activity.

The raw export contains 21 exact IC50 records with numeric values in nM, representing 17 unique ChEMBL molecule IDs.
This is a raw-file count, before the source-level review documented in the original notebook.

## Existing notebook curation outputs

The archived notebook reports:
- 44 exact logIC50 records retained for a separate conversion workflow.
- 21 exact conventional IC50 records initially reviewed.
- 9 conventional IC50 records marked `PROVISIONAL_KEEP`, 7 marked `KEEP`, and 5 marked `EXCLUDE` after the documented source review.
- 16 conventional IC50 observations retained (`KEEP` + `PROVISIONAL_KEEP`).
- Combined activity table: 60 observations (44 logIC50 + 16 IC50), representing 58 unique ChEMBL molecules.
- Two molecule IDs have repeated observations in that combined table.

The notebook uses `pIC50 = 6 - logIC50_original` for the logIC50 endpoint, with the convention documented there as
`log10(IC50 in µM)`. This convention and its supporting primary sources must be checked and cited before public release.

## External synthesized-compound workbook

- Shape: 13 rows × 4 columns.
- Columns: `ID`, `SMILES`, `IC50`, `Unit`.
- Compound IDs: K1–K6, K1I–K6I, and Indole.
- The listed IC50 unit is µM.

This external set must remain independent from training, feature selection, and hyperparameter optimization. Any external
validation must use a frozen model and a fully documented structure/endpoint conversion workflow.

## Scientific cautions

1. The ChEMBL export contains heterogeneous endpoint types. Do not merge Ki, percentage inhibition, qualitative Activity,
   conventional IC50, and logIC50 without a defensible endpoint harmonization protocol.
2. The target is yeast alpha-glucosidase MAL62, not automatically equivalent to human alpha-glucosidase.
3. The external set is small (13 compounds); external metrics will have substantial uncertainty and should be interpreted cautiously.
4. The original notebook has a large number of cells and saved outputs. Re-run from a clean kernel and reconcile all saved
   metrics against freshly generated outputs before reporting them.
5. The previously reported external R² is negative; this indicates the model did not outperform the test-set mean baseline
   on that external set. Do not describe the current model as predictive or validated without further work.

## Next audit steps

- Verify the original literature convention and primary-source citations for all 44 logIC50 records.
- Reconcile repeated measurements and assay/document provenance.
- Reproduce the 58-molecule activity table from raw data.
- Check structure retrieval and standardization, including stereochemistry.
- Recompute descriptors and all model metrics from a clean environment.

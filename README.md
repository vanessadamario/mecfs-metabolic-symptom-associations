# **Metabolic and Oxidative Stress Markers in ME/CFS: A Pilot Study**

## Irina Rozenfeld, Sejal Jain, Violetta Renesca, Mathan Kannayan, Vanessa D'Amario, Ph.D.

[![Python 3.13.5](https://img.shields.io/badge/Python-3.13.5-blue.svg)](environment.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Research code for an exploratory study of associations between metabolic, nutritional, and oxidative stress markers and patient-reported fatigue, mental health, and pain in **myalgic encephalomyelitis / chronic fatigue syndrome (ME/CFS)**.

> **Study at a glance:** 28 participants · 125 biomarkers in the study panel · 18 questionnaire-derived scores · 3 analysis notebooks

[Highlights](#highlights) | [Study Overview](#study-overview)

## **Highlights**

- **BAIBA and motivational fatigue:** higher β-aminoisobutyric acid (BAIBA) concentrations were associated with lower MFI Reduced Motivation scores. The manuscript reports this as the only association surviving false discovery rate (FDR) correction.
- **Sensitivity to extreme values:** the BAIBA association retained its direction and a small p-value after marker-specific interquartile range (IQR) outlier exclusion.
- **Secondary potassium signals:** higher potassium concentrations were associated with lower mental fatigue and depression scores and higher emotional well-being and mental health summary scores. These associations did not survive the manuscript’s FDR correction.
- **Selection stability:** BAIBA was selected first in all 27 saved leave-one-out iterations. The notebooks summarize how often exact model specifications recur and how their coefficients vary when individual participants are omitted.

The study is exploratory and observational. Its findings identify candidates for replication in larger, independent cohorts; they do not establish causal effects or treatment benefits.

## **Study Overview**

The study asks whether differences in biochemical measurements **within a cohort of people with ME/CFS** are associated with differences in symptom burden. Participants met the Canadian Consensus Criteria for ME/CFS. 

The Genova Diagnostics NutrEval panel covered amino acids, organic acids, fatty acids, micronutrients, oxidative stress markers, and selected exposure markers across several biospecimen types. In particular, BAIBA is a plasma amino acid measurement, potassium comes from red blood cell elemental analysis, and 8-OHdG is a urinary oxidative DNA damage marker. Potassium results here should be interpreted in the context of that assay and specimen.

Patient-reported outcomes cover four questionnaire families:

| Instrument | Measures represented in the study |
|---|---|
| Multidimensional Fatigue Inventory (MFI) | General fatigue, physical fatigue, mental fatigue, reduced activity, reduced motivation |
| Short Form-36 Health Survey (SF-36) | Eight domains and physical and mental health summaries |
| Hospital Anxiety and Depression Scale (HAD) | Anxiety and depression |
| Brief Pain Inventory (BPI) | Pain interference |

These yield 18 scores. The manuscript excludes SF-36 Role-Physical because of near-zero variance, leaving 17 outcomes for its regression analyses. The notebooks load the study’s existing scores; they do not reconstruct all questionnaire scores from individual items. See [implementation notes](#implementation-notes) for differences between the manuscript analysis and current screening code.

## **Analysis Workflow**

```mermaid
flowchart LR
    A[Original study CSV exports] --> B[Preprocessing and quality checks]
    B --> C[Processed scores and biomarkers]
    C --> D[Python univariate screening]
    D -. Candidate associations .-> E[Stepwise and leave-one-out fits in JMP]
    E --> F[Saved JMP Excel workbook]
    F --> G[Python selection-stability summaries and figures]
```

The Python notebooks cover preprocessing, univariate screening, and summarization of saved JMP fits. The JMP fitting step was performed outside these notebooks. Recreating those fits requires the original JMP analysis setup; the original workbook is the input for regenerating their summaries.

## **Repository Structure**

```text
mecfs-metabolic-symptom-associations/
├── Visualization_Preprocessing.ipynb    # Study corrections, numeric exports, quality checks
├── Univariate_Associations.ipynb        # OLS screening and IQR sensitivity analysis
├── JMP_LOO_All_Folds_Stable_Pairs.ipynb  # Summaries of saved JMP model sequences
├── environment.yml                     # Conda environment specification
├── docs/images/                        # Summary figures copied from saved notebook outputs
├── LICENSE                             # MIT license for the code
├── data/                               # Required local study inputs; not included
└── output/                             # Generated tables and figures; not included
```

The `data/` and `output/` directories are excluded from version control. The notebooks retain saved outputs that can be inspected without access to the private input files.


## Contact

For scientific questions or data-access requests, contact the corresponding authors:

- **Vanessa D’Amario:** [vdamario@nova.edu](mailto:vdamario@nova.edu)
- **Irina Rozenfeld:** [rozenfel@nova.edu](mailto:rozenfel@nova.edu)

For code questions or reproducibility issues, please [open a GitHub issue](https://github.com/vanessadamario/mecfs-metabolic-symptom-associations/issues).

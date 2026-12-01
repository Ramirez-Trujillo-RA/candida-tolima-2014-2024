# Candida infections in Tolima (2014–2024) — data and reproducible analyses

[![Article DOI](https://img.shields.io/badge/Article-DOI-blue)](https://doi.org/10.1371/journal.pone.0354684)
[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20817342.svg)](https://doi.org/10.5281/zenodo.20817342)

This repository contains R scripts, Excel workbooks, public de-identified datasets, and figure and table outputs supporting the published study of candidiasis in a high-complexity hospital in Tolima, Colombia, during 2014–2024. The materials support inspection, reproduction and reuse of the reported analyses.

## Published article

Ramírez-Trujillo RA, Carvajal-Hernández P, González Á (2026). Clinical and microbiological epidemiology of *Candida* infections in a high-complexity hospital in Tolima, Colombia (2014–2024). *PLOS ONE*, 21(7), e0354684.

- Published: 24 July 2026.
- Article DOI: [10.1371/journal.pone.0354684](https://doi.org/10.1371/journal.pone.0354684).
- Archived data and code: [10.5281/zenodo.20817342](https://doi.org/10.5281/zenodo.20817342) (Zenodo v1.1.1, 23 June 2026).
- PMID: [42497227](https://pubmed.ncbi.nlm.nih.gov/42497227/).

## Authors and ORCID

- Rafael Augusto Ramírez-Trujillo — [ORCID](https://orcid.org/0000-0001-9355-1765)
- Paula Katerine Carvajal Hernández — [ORCID](https://orcid.org/0000-0002-5024-1019)
- Ángel González Marín — [ORCID](https://orcid.org/0000-0002-7052-7938)

## Research group and institutional recognition

The Microbiology Research Group (MICROBA), Universidad de Antioquia, Medellín, Colombia, is acknowledged in the documentation of this research. This recognition does not change authorship, copyright ownership or licensing of the research materials.

## Contents

| Location | Contents |
| --- | --- |
| `Public_datasets/` | Two de-identified record-level datasets |
| `Figure1_trend/` | Source files and outputs for Figure 1 |
| `Figure2_flowchart.ppt/` | Source files and outputs for Figure 2 |
| `figure3_age_repo/` | Source files and workflow for Figure 3 |
| `Figure4_PUBLIC.xls/` | Source files and outputs for Figure 4 |
| `figure5_mca_repo/` | Source files and workflow for Figure 5 |
| `table1_models/` | Source files and outputs for Table 1 |
| `table2_models_repo/` | Source files and outputs for Table 2 |
| `table3_models/` | Source files and outputs for Table 3 |

## Public datasets

| File (in `Public_datasets/`) | Records | Unit |
| --- | ---: | --- |
| `BD_administrativeclinical_records_public.xlsx` | 987 | Administrative/clinical records |
| `BD_microbiology_laboratory_records_public.xlsx` | 314 | Microbiology laboratory records of *Candida* spp. isolates |

The administrative/clinical and microbiology datasets are independent and are not linked at the patient or record level. Record counts must not be interpreted as counts of unique patients or combined across the two datasets.

## Reproduce the analyses

1. Download the archived package from Zenodo for the exact deposited version, or clone this repository to inspect the current documentation and files.
2. Open the folder corresponding to the target figure or table.
3. For R-based analyses, open the relevant script in R or RStudio, inspect its package requirements and input paths, and use the accompanying public dataset or workbook specified by that workflow.
4. Compare the generated results with the stored outputs and the corresponding figure or table in the published article. For non-R materials, consult the supplied source files.

The repository includes materials for Figures 1–5 and Tables 1–3. Consult the published Methods section for analytical definitions, denominators and interpretation. The instructions above are a general navigation guide, not a claim that every script has been independently rerun in a clean environment.

## Data privacy

The public datasets were prepared to support reproducibility while protecting patient privacy. Direct identifiers, exact dates, and variables that could facilitate re-identification were removed. Only year-level temporal information and variables required for reproducibility are retained.

Original restricted source records containing direct identifiers or exact dates are not publicly available due to ethical and legal restrictions.

## Licenses

- Analysis scripts and reproducible materials: MIT License, unless otherwise stated.
- Public de-identified datasets: CC BY 4.0, unless otherwise stated in the corresponding data-use notes.

## Citation and versioning

Please cite both the published article and the archived research materials when using this repository:

- **Article:** [10.1371/journal.pone.0354684](https://doi.org/10.1371/journal.pone.0354684).
- **Data and reproducible materials (v1.1.1):** [10.5281/zenodo.20817342](https://doi.org/10.5281/zenodo.20817342).
- **Citation metadata:** [CITATION.cff](CITATION.cff).

The GitHub `main` branch may receive documentation updates. The archived Zenodo version remains the reference for reproducibility of the published article. Documentation updates do not constitute a new archived release.

# Track 1: BA Labor Market in China (2026 Final)

## Project summary
This repository contains the final artifacts for our MGS 4701 Track 1 study of the 2026 Business Analytics (BA) labor market in China. The project began with an A1 pilot of 110 manually collected BOSS Zhipin postings (91 eligible after cleaning) and was expanded in A2 to 234 collected postings (194 eligible after cleaning) across first-tier and new first-tier cities. We cleaned and standardized the data, classified role families, extracted core skills and AI mentions with regular-expression (regex) keyword matching, manually coded a 150-posting gold set, and validated machine extraction against human coding (F1 = 0.414; Cohen's Kappa = 0.408). The final analysis reports role distribution, skill prevalence by role family, and a conservative AI-demand estimate from the human-coded gold set (8.7%, 13/150). The repository includes the raw and cleaned datasets, codebooks, collection protocol, notebooks, validation outputs, figures, AI use log, and contribution statement.

## Research question
What Business Analytics-related roles are being advertised in China's first-tier and new-tier cities in 2026, and what core technical and AI-related skills do they require across different role families?

## Repository structure
- `notebooks/01_cleaning.ipynb` — data cleaning, role classification, eligibility marking, and gold-set sampling.
- `notebooks/02_M6_M8_Analysis.ipynb` — regex skill extraction, AI flag, and EDA figures/tables.
- `notebooks/03_Validation.ipynb` — machine-vs-human validation (F1) and inter-coder agreement (Cohen's Kappa).
- `data/raw/` — raw A1 and A2 collected files.
- `data/cleaned/` — cleaned A1/A2 datasets and the 194-posting clean pool.
- `data/documentation/` — codebooks, collection protocol, gold-set files, and machine extraction results.
- `reports/figures/` and `reports/tables/` — figures and tables used in the report.
- `archive/` — previous script kept for historical traceability (not part of the final pipeline).
- `docs/` — final report, AI use log, contribution statement, and data dictionary.

## Data files
- A1 raw: `data/raw/job_data.csv`
- A1 cleaned: `data/cleaned/boss_pilot_cleaned.csv`
- A2 raw: `data/raw/job_data_A2.csv` and `data/raw/boss_pilot_A2_raw_merged.csv`
- A2 cleaned: `data/cleaned/boss_pilot_A2_cleaned.csv`
- Analysis-ready pool: `data/cleaned/clean_pool_for_gold_set.csv` (194 eligible postings)
- A1 gold-set template: `data/documentation/gold_set_to_code.csv`
- A2 gold-set template: `data/documentation/gold_set_to_code_A2.csv`
- Human-coded gold set: `data/documentation/Goldset_Coder_B_150.csv` and `data/documentation/Goldset_Coder_C_50.csv`
- Machine extraction output: `data/documentation/machine_extraction_results_A2.csv`
- Codebook: `data/documentation/codebook.md` (A1) and `data/documentation/codebook_A2.docx` (A2)
- Collection protocol: `data/documentation/collection_protocol.md`

## How to reproduce
1. Clone this repository.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn openpyxl`.
3. Open the `notebooks/` directory and run the notebooks in order: `01_cleaning.ipynb` → `02_M6_M8_Analysis.ipynb` → `03_Validation.ipynb`.
4. Run from the `notebooks/` working directory because the notebooks use relative paths such as `../data/...`.
5. Collection was manual; the collection procedure is documented in `data/documentation/collection_protocol.md`. The code pipeline starts from the raw CSV and runs through the figures and validation outputs.

## Validation
`03_Validation.ipynb` produces:
- Machine vs human gold set: Precision = 0.375, Recall = 0.462, F1 = 0.414.
- Inter-coder agreement on 50 postings: Cohen's Kappa = 0.408.
The final AI-demand estimate uses the human-coded gold set, not the raw machine count of 17/194.

## Known gaps and biases
- Manual convenience sample, not a random sample.
- BOSS Zhipin only; possible undercoverage of state-owned enterprises and other channels.
- Regex extraction cannot reliably distinguish mandatory requirements from optional or "plus" mentions for AI skills.
- Human coders had moderate agreement (Kappa = 0.408) on ambiguous AI requirements.
- Some salary fields are missing or ambiguous; salary comparisons are not part of the final reported results.

## AI use log
- Helped debug Python code errors in Precision, Recall, F1-score and Cohen's κ calculations, for example merging tables and formatting confusion matrices; suggested wording for organizing regex error examples.
- Helped check the arithmetic for the Tier 1 vs. New Tier 1 breakdown and suggested wording for the two-point comparison.
- Helped supplement missing parts of the text, and check grammar and provide formatting suggestions.
- All content was reviewed and verified by Group 3 members to ensure correctness.

## Contribution

### A1 (Project brief and pilot)
- Yingqi Liu — data collection; data cleaning; analysis; A1 codebook; GitHub repository.
- Sitong Guo — data collection.
- Wenqian Li — A1 report writing.

### A2 (Analysis-ready dataset, validation and exploratory findings)
- All members — M0 finalization of research question, keywords, schema and variables; M1 data collection (each member collected about 40 records).
- Yingqi Liu — M2 cleaning and merging of raw/cleaned data; M6 automated skill extraction; M8 figures; M10 repository, README and AI log.
- Sitong Guo — M3 codebook and skill definitions; M4 150-posting gold-set design/coding; M7 validation design and interpretation.
- Wenqian Li — M5 independent double-coding of the 50-posting subsample; M9 A2 report writing.
- Sitong Guo and Wenqian Li — double-blind coding of the 50-posting validation subsample.

### Final report (A3)
- Yingqi Liu — Section 3 (Data Provenance & Methodology); Section 65(Findings); appendix data dictionary; repository organization and final tag.
- Sitong Guo — Section 4 (Validation); Section 6 (Advanced Analytics: diagnostic decomposition and constrained decision problem; Lab 3 and Lab 4).
- Wenqian Li — Title Page; Executive Summary; Introduction and Research Question; Limitations and Recommendation; final report compilation and formatting.

## Final report
- Final report: `Final_Report.docx` (stored in the repository/project root).
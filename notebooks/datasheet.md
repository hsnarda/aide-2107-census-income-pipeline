# Datasheet: Census-Income (KDD)

*Copy these answers into the Classroom template if the headings differ. Check every fact against the UCI page and `census-income.names`.*

## Motivation
- **Purpose:** Predict whether a person's income is above 50,000 US dollars a year (binary classification). Created by the US Census Bureau data; donated to UCI by Terran Lane and Ronny Kohavi.
- **Our use:** Term project AIDE2107 (end-to-end pipeline, explanation, ethics).

## Composition
- **Source:** Weighted data from the 1994 and 1995 Current Population Surveys (US Census Bureau). Page: https://archive.ics.uci.edu/dataset/117/census+income+kdd
- **Size (UCI page):** 299,285 instances, 41 features. Files: `census-income.data` (about 199,523 rows) and `census-income.test` (about 99,762 rows).
- **Target:** Income, binned at 50K (`- 50000.` / `50000+.`). Taken from "total person income". Low-income class is about 94 % (`.names` file).
- **Sensitive columns:** age, sex, race, hispanic origin, citizenship, birth country, state of previous residence.
- **Known problems:** `?` for missing values; `Not in universe` means "question does not apply"; many duplicate or conflicting rows (the `.names` file reports 46,716 for the train file and 20,936 for the test file); `instance_weight` is a survey weight and must not be a feature.
- **No direct identifiers:** no names, no ID numbers.

## Collection process
Survey data collected by the US Census Bureau (CPS 1994-95). We did not collect any data.

## Preprocessing (our pipeline, `notebooks/02_transform_load.ipynb`)
Train and test joined; names added; label to 0/1; `?` to missing; duplicates removed before any split; columns removed (`instance_weight`, `year`, parents' birth countries, columns with more than 40 % `?`); remaining missing values set to `Unknown`; 5 code checks. Row counts after each step are in the notebook.

## Uses
- Suitable: teaching, classification practice, fairness and privacy exercises.
- **Not suitable:** real decisions about people (hiring, credit, benefits). The data is old (1994-95), from the USA, and income categories and society have changed.

## Distribution and licence
CC BY 4.0 (Creative Commons Attribution). Citation: Lane, T. & Kohavi, R. (2000). Census-Income (KDD) [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5N30T

## Maintenance
Static historical dataset; no updates expected.

## Personal data and KVKK
- **Is it personal data?** The records have no names or IDs and come from a public-use survey file, so they are anonymised in practice. But combinations of age, sex, race, birth country and state can still make a person identifiable (see k analysis in notebook 05a), so we treat it carefully.
- **Special category:** race and ethnic origin are special categories of personal data in KVKK (Article 6). We keep `race` only to measure fairness.
- **Columns removed because the task does not need them:** `instance_weight`, `year`, `father_birth_country`, `mother_birth_country`, and columns with too many `?`.
- *This is our analysis for the course, not legal advice.*

# Report draft: Person B sections

*Short English drafts for the 2-page report. Replace [X] with real numbers from the notebooks. Person A's sections and yours must fit in 2 pages together, so shorten if needed.*

## Data preparation (ETL or ELT)

We joined the official train and test files of Census-Income (KDD) (299,285 rows before cleaning) and added the column names from `census-income.names`. The raw files stay unchanged in `data/raw/`. In staging we turned the label into 0/1, fixed types, marked `?` as missing and removed [X] duplicate rows before any split, so no row can appear in both train and test. `Not in universe` is kept as its own category because it means "question does not apply", not "unknown". The curated table has [X] rows and [X] columns. We removed `instance_weight` (a survey weight; the dataset documentation advises against using it as a feature), `year`, the parents' birth countries and [X] columns with more than 40 % `?`. Five code checks (target not missing and binary, age 0-120, weeks worked 0-52, expected columns, no missing values or duplicates) stop the pipeline if they fail. A row-count table in the notebook shows each step.

**ETL vs ELT.** ETL transforms data before it is loaded into the target system and often does not keep the raw form. ELT loads the raw data first and transforms it inside the target. Our pipeline is closer to ELT: raw data is stored first and unchanged, all transformations run afterwards on that copy and can be changed and re-run. It is only ELT-like because we use pandas in a notebook, not a data warehouse.

## Ethics, privacy and security

**Fairness.** [Person A: one or two sentences with the F1/recall gap between sex, race and age groups.]
**Re-identification.** The data has no names or IDs, but age, sex, race, birth country and state can be combined. The smallest group has k = [X] rows for these columns. [If k = 1: after grouping age into ranges, k = [X] and F1 changed from [X] to [X].]
**Threat map.** For each of six pipeline steps we listed one privacy risk, one security risk and one measure (`docs/threat_map.md`), for example checks on the downloaded file, no secrets in the repository and no individual rows in slides.
**KVKK.** The records are anonymised survey data, but race and ethnic origin are special categories in KVKK Article 6, so we keep `race` only for the fairness check and removed the parents' birth countries and other columns the task does not need. Datasheet and model card are in `docs/`.

## Use of AI tools

We used Claude to choose the dataset, plan the work, and write and explain code for data preparation, explanations and documents. Every use is in `prompts.md` with the prompt, the AI's answer, our changes and how we checked it. Code was run on the real data in Colab and we can explain every line. [Add: what you changed or found wrong in the AI output.]

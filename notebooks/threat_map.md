# Threat map

One privacy risk, one security risk and one measure for each pipeline step.
Dataset: Census-Income (KDD), 1994-95, US Census Bureau, CC BY 4.0.

| Pipeline step | Privacy risk | Security risk | What we do against it |
|---|---|---|---|
| 1. Extract (download from UCI, load in Colab) | The records describe real people (age, sex, race, birth country, state). Colab runs on Google servers, so the data leaves our own computers. | The downloaded file could be changed or damaged (wrong source, broken download). | Download only from the UCI page; check row and column counts (`assert`); keep `data/raw/` unchanged; no private data is uploaded to Colab. |
| 2. Stage (clean, types, duplicates) | Cleaning can keep columns we do not need (for example parents' birth countries), which breaks data minimisation. | A cleaning script with a bug can silently damage the data (wrong columns, shifted columns). | Drop columns the task does not need and give a reason for each; run code checks (age range, target not missing, expected columns); keep the row-count table. |
| 3. Curated (final table) and GitHub | Combinations such as age + sex + race + birth country + state can point to a single person (re-identification, see k in notebook 05a). | A public repository lets anyone copy the data; tokens or passwords could be committed by mistake. | Report k and generalise (age groups) if k = 1; no names or IDs in the data; no secrets in notebooks or `prompts.md`; check repo visibility before submission. |
| 4. Train the model | A flexible model (deep trees) can memorise rare rows, so a person's record could leak through the model (membership inference). | Packages installed with `pip` could be unsafe or change behaviour between runs. | Use `min_samples_leaf`, compare train and test scores, share no model file with training rows inside; fix `random_state`; use well-known packages and note versions. |
| 5. Explain (SHAP, permutation importance) | SHAP plots for single predictions show one real person's attributes. | Explanations can be misread and used to hide unfair behaviour (a "good-looking" explanation is not a fairness proof). | Use a random sample, show only categories (no IDs), and check fairness separately by group (notebook 05a). |
| 6. Share (report, presentation, GitHub) | Stating or showing individual rows in slides. | Others could reuse the model without knowing its limits (1994-95 data, class imbalance). | Show only aggregated results; publish datasheet and model card with limits; give the licence and the DOI of the dataset. |

*Fill in or change the cells so that they match what you really did. Keep the table in the lecture format if it differs.*

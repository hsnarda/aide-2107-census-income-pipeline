# Model card

*Items in [brackets] must be filled by Person A from `03_model.ipynb` and `05a_fairness_privacy.ipynb`. Do not leave brackets in the final version.*

## Model details
- **Task:** Classify whether income is above 50K (`income_over_50k` = 1).
- **Models:** Baseline `DummyClassifier(strategy="most_frequent")`; main model [decision tree / random forest, with parameters].
- **Version / date / authors:** [date], [names].
- **Libraries:** scikit-learn [version], pandas [version].

## Intended use
- Course project to practise a full pipeline, explanation and ethics checks.
- **Out of scope:** any real decision about a person (hiring, credit, insurance, benefits).

## Data
- Census-Income (KDD), 1994-95 (see `docs/datasheet.md`).
- Train/test: [official split / own split, why]. Duplicates were removed before the split.
- Features: [number] columns; `instance_weight` is not used. Sensitive columns as features: [yes/no].

## Metrics (test set)
| Model | F1 | Recall | PR-AUC | Accuracy |
|---|---|---|---|---|
| Baseline (most frequent) | [ ] | [ ] | [ ] | [ ] |
| [Main model] | [ ] | [ ] | [ ] | [ ] |

About 94 % of rows are low income, so accuracy alone is misleading (the baseline is already about 94 % accurate). F1, recall and PR-AUC are reported.

## Explanations
Permutation importance and SHAP (`04_xai.ipynb`). Most important features: [from the notebook].

## Fairness
Results by sex, race and age group: [metric table from 05a: F1/recall per group, gap between groups]. Main finding: [one or two sentences].

## Privacy
Smallest group size k: [value] for [columns]. Generalisation used: [age groups]. Effect on the model: [change in F1].

## Limitations and risks
- Data from 1994-95 USA; the world and incomes have changed.
- Strong class imbalance; the model can miss many high earners.
- Missing values and `Not in universe` handling is a design choice and affects results.
- Group differences in performance can cause unfair outcomes if the model is used on people.
- Explanations show association in the model, not cause.

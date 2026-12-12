# A4 Coding-Agent Specification
## Queens Property Sale Binary Classifier

### 1. Project intent

Implement a reproducible machine-learning pipeline that predicts whether an eligible Queens residential property sale will exceed the median sale price of comparable eligible properties in the same ZIP code over the preceding 12-month period.

The implementation must follow the research decisions established in Assignment 3 and produce reusable components for Assignment 5.

### 2. Scope

The coding agent is responsible for:

- Loading the 2024 and 2025 Queens property-sale workbooks.
- Loading PLUTO 24v2 property data.
- Cleaning and filtering eligible transactions.
- Joining transactions to PLUTO property records.
- Generating rolling 12-month ZIP-code median labels.
- Engineering the five A3-selected features.
- Building a reproducible preprocessing and training pipeline.
- Training a baseline and at least two machine-learning models.
- Running controlled experiments and recording results.
- Evaluating temporal performance and feature drift.
- Saving the selected trained model and its metadata.
- Producing a standalone feature-generation module reusable in A5.

### 3. Data and labelling rules

Follow the existing A3 definitions:

**Eligible sale**
- Building class category 01, 02, or 03.
- Sale price greater than or equal to $10,000.
- Successfully matched to a PLUTO tax lot with a valid ZIP code.

**Comparison window**
- Preceding 12 months ending the day before the target sale date.
- Comparisons must be eligible sales in the same ZIP code.

**Target label**
- `1`: Sale price strictly above the comparison median.
- `0`: Sale price equal to or below the comparison median.
- Exclude a target transaction if fewer than 20 eligible comparison sales exist.

Do not use the target transaction itself when calculating its comparison median.

### 4. Required features

Implement the five features selected in A3:

1. `age_at_sale`: Sale year minus year built.
2. `zip_historic_vol`: Rolling 12-month transaction count in the ZIP code.
3. `bldg_density_ratio`: Building area divided by lot area.
4. `sale_season`: Quarter extracted from the sale date.
5. `units_per_floor`: Residential units divided by number of floors.

Do not include `SALE PRICE`, price-per-square-foot, or other features derived from the target transaction's sale price.

Do not silently add or remove features. Document any proposed changes and obtain approval before changing the A3 feature set.

### 5. Preprocessing and modelling

Follow A3 research decisions:

- Target-encode categorical variables where they are included in the approved feature set.
- Robust-scale numerical variables.
- Apply minor feature-level winsorization for extreme values where justified.
- Do not use complex oversampling without evidence that it is needed.
- Use a tree-based baseline and evaluate XGBoost and LightGBM as candidate models.
- Use Optuna for hyperparameter optimization.
- Evaluate feature importance using SHAP and permutation importance.

All preprocessing must be fitted using training data only. Prevent target leakage during target encoding, scaling, winsorization, and feature engineering.

### 6. Required data acceptance checks

The completed pipeline must report and verify these assignment reference counts:

| Check | Expected |
|---|---:|
| Eligible 2025 sales joined to PLUTO | 7,908 |
| Labelled 2025 rows with at least 20 comparison sales | 7,894 |
| January–June labelled rows | 3,750 |
| January–June positive-class share | 54.1% |
| July–December labelled rows | 4,144 |
| July–December positive-class share | 53.1% |

If counts differ, investigate and document the cause. Do not artificially modify data to force the expected counts.

Include checks for duplicate PLUTO records, invalid ZIP codes, missing values, duplicate transactions, and join cardinality.

### 7. Validation and experiments

- Establish a simple benchmark before training advanced models.
- Train at least two candidate machine-learning models.
- Conduct three to five controlled comparisons after the benchmark.
- Change one experimental factor at a time.
- Record the expected outcome before each experiment.
- Use time-ordered cross-validation on January–June data only.
- Reserve July–December for the final holdout evaluation.
- Do not use holdout results to tune or select models.

A3 identifies ROC-AUC and Precision-Recall curves as primary evaluation measures. Report both, and document the final model-selection metric explicitly rather than silently changing the A3 decision.

Save experiment configurations and results in the repository.

### 8. Drift and explainability

- Use SHAP for model explainability.
- Report the most important model drivers.
- Assess whether the strongest drivers make sense for Queens residential properties.
- Compare the January–June and July–December distributions for two or three important features.
- Use PSI or another documented drift measure.
- Explain the implications of any detected drift for A5.

### 9. Required outputs

The final implementation must produce:

- A reproducible one-command pipeline.
- A standalone `features.py` module.
- A preprocessing module.
- Model training and evaluation scripts.
- YAML or JSON experiment configurations.
- Saved experiment results.
- A selected trained model.
- Model metadata containing:
  - Model version.
  - Training date range.
  - PLUTO dataset version (24v2).
  - Ordered feature list.
  - Classification threshold, if applicable.
- An example raw property input with its generated features and prediction.
- An `A4.md` report documenting results, comparisons, model selection, holdout performance, explainability, drift, and deviations from A3.

### 10. Exclusions and restrictions

- Do not modify the original A3 repository.
- Do not fabricate results, metrics, or expected model performance.
- Do not train or tune on the final holdout period.
- Do not introduce target leakage.
- Do not silently change A3 feature definitions.
- Do not hardcode expected outputs in place of actual calculations.
- Do not claim the pipeline is reproducible unless it can be executed from a clean environment using documented dependencies.

### 11. A3 decisions requiring review

Before finalizing implementation, identify and report:

1. Whether ZIP code and building class should be included alongside the five engineered features, given the A3 preprocessing discussion.
2. How ROC-AUC and Precision-Recall results will be used for final model selection.
3. Why the original A3 notebook reports 14,311 labelled rows while the A4 acceptance target is 7,894.
4. Whether the original PLUTO join creates duplicate or incorrect matches.

Do not resolve these issues by silently changing the research design.

### 12. Definition of completion

The implementation is complete only when:

- The pipeline executes reproducibly.
- All required acceptance checks are reported.
- Deviations are explained.
- The benchmark and candidate experiments have saved results.
- Temporal validation and final holdout evaluation are complete.
- The selected model and metadata are saved.
- The feature module works independently of the training script.
- The A4 report contains all required findings.

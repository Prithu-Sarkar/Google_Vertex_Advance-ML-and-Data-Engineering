# BigQuery ML & TensorFlow Data Validation — Project Summary

**Platform:** Google Cloud (Qwiklabs)
**Tools:** BigQuery ML, Vertex AI Workbench, TensorFlow Data Validation (TFDV)
**Date Completed:** March 2026

---

## Overview

This project covered two end-to-end machine learning workflows on Google Cloud: building a purchase-prediction classifier using BigQuery ML on ecommerce data, and performing advanced dataset validation using TensorFlow Data Validation (TFDV) on taxi fare data.

---

## Part 1 — BigQuery ML: Ecommerce Purchase Prediction

### Objective
Predict which first-time website visitors are likely to return and make a purchase, using raw Google Analytics session data stored in BigQuery.

### Dataset
`data-to-insights.ecommerce.web_analytics` — a public BigQuery dataset containing ecommerce visitor session logs.

### Key Findings

| Metric | Value |
|--------|-------|
| Total unique visitors | ~741,721 |
| Total purchasers | ~17,008 |
| Conversion rate | ~2.3% |

### Model 1 — Baseline Classifier

- **Model type:** `logistic_reg`
- **Features:** `bounces`, `time_on_site`
- **Training period:** Aug 2016 – Apr 2017
- **Evaluation metric (roc_auc):** `0.72` — *Decent*

### Model 2 — Improved Classifier (Feature Engineering)

Additional features added to improve predictive power:

- Maximum checkout progress reached (`eCommerceAction.action_type`)
- Traffic source, medium, and channel grouping
- Device category (mobile, tablet, desktop)
- Geographic location (country)
- Page views

- **Model type:** `logistic_reg`
- **Evaluation metric (roc_auc):** `0.91` — *Good*
- **Improvement:** +26% over baseline model

### Prediction Results (July 2017)

- Top 6% of visitors by predicted probability account for ~50% of all future purchasers
- Only 0.7% of first-time visitors make a return purchase overall
- Targeting the top 6% improves **marketing ROI by 9x** compared to targeting all visitors

### Output Fields from Prediction Query

| Field | Description |
|-------|-------------|
| `predicted_will_buy_on_return_visit` | 1 = predicted to buy, 0 = not |
| `predicted_will_buy_on_return_visit_probs.label` | Binary yes/no label |
| `predicted_will_buy_on_return_visit_probs.prob` | Model confidence (0–1) |

---

## Part 2 — TensorFlow Data Validation (TFDV)

### Objective
Use TFDV to explore, validate, and monitor a taxi fare dataset for ML readiness, covering statistics generation, schema inference, anomaly detection, and drift/skew analysis.

### Environment
Vertex AI Workbench (JupyterLab) on Google Cloud, using the `training-data-analyst` GitHub repository.

### Workflow

**1. Install & Setup**
Installed `tensorflow_data_validation[visualization]` and resolved dependency issues (`dill`, `apache-beam`) in the Jupyter environment.

**2. Load Data**
Loaded training and test CSV files into Pandas DataFrames from:
`/home/jupyter/training-data-analyst/.../labs/data/`

**3. Compute Statistics**
Used `tfdv.generate_statistics_from_dataframe()` to compute descriptive statistics including feature distributions, missing value rates, min/max ranges, and value counts.

**4. Visualize Statistics**
Used `tfdv.visualize_statistics()` to render an interactive Facets dashboard showing the shape and distribution of every feature.

**5. Infer Schema**
Used `tfdv.infer_schema()` to automatically generate a schema mapping each feature to its data type, value boundaries, and presence constraints.

**6. Anomaly Detection & Schema Validation**
Evaluated the test dataset against the inferred schema to identify anomalies, drift, and skew between training and evaluation data splits.

---

## Key Concepts Learned

- **BigQuery ML** enables training and deploying ML models directly in SQL — no infrastructure required
- **ROC-AUC** measures classification model quality; values closer to 1.0 indicate better performance
- **Feature engineering** significantly improves model performance (0.72 → 0.91 roc_auc in this project)
- **TFDV** is essential for understanding data quality before and during ML pipeline deployment
- **Schema inference** automates the detection of data type mismatches, missing fields, and distribution anomalies

---

## Technologies Used

`BigQuery ML` · `SQL` · `Vertex AI Workbench` · `TensorFlow Data Validation` · `Apache Beam` · `Python` · `Pandas` · `Google Cloud Platform`

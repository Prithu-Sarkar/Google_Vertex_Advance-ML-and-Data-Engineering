# Google Cloud ML Engineering Portfolio

**Name:** [Your Name]
**Platform:** Google Cloud Skills Boost (Qwiklabs)
**Completion Date:** March 2026

---

## Overview

This portfolio documents the completion of three hands-on Google Cloud machine learning labs, covering end-to-end ML workflows from data exploration and validation to model training, containerization, and cloud deployment.

---

## Lab 1 — BigQuery ML: Predict Customer Purchases

**Difficulty:** Intermediate
**Tools:** BigQuery ML, SQL, Google Cloud Console

### What I Did
Analyzed raw ecommerce session data from Google Analytics stored in BigQuery and built classification models to predict which first-time visitors would return and make a purchase.

### Key Results

| Metric | Value |
|--------|-------|
| Total unique visitors analyzed | ~741,721 |
| Baseline model roc_auc | 0.72 *(decent)* |
| Improved model roc_auc | 0.91 *(good)* |
| Marketing ROI improvement | 9x by targeting top 6% of visitors |

### Skills Demonstrated
- Writing advanced SQL with CTEs and window functions in BigQuery
- Training logistic regression classification models using BigQuery ML
- Feature engineering — adding device type, traffic source, geography, and checkout progress features
- Evaluating model performance using ROC-AUC
- Running batch predictions and interpreting probability outputs

---

## Lab 2 — Advanced Visualizations with TensorFlow Data Validation (TFDV)

**Difficulty:** Advanced
**Tools:** Vertex AI Workbench, JupyterLab, TensorFlow Data Validation, Apache Beam, Pandas

### What I Did
Used TensorFlow Data Validation to explore, validate, and monitor a taxi fare dataset for ML readiness inside a Vertex AI Workbench Jupyter environment.

### Workflow Completed

1. Provisioned a Vertex AI Workbench instance and configured JupyterLab
2. Cloned the `training-data-analyst` GitHub repository
3. Installed and configured TFDV with dependency resolution (`dill`, `apache-beam`)
4. Loaded training and test datasets into Pandas DataFrames
5. Computed descriptive statistics using `tfdv.generate_statistics_from_dataframe()`
6. Visualized feature distributions interactively using `tfdv.visualize_statistics()`
7. Inferred a data schema automatically using `tfdv.infer_schema()`
8. Detected anomalies, drift, and skew between training and evaluation data splits
9. Froze the schema for use in production ML pipelines

### Skills Demonstrated
- Setting up and navigating Vertex AI Workbench
- Data quality analysis and schema validation for ML pipelines
- Identifying and resolving data drift and skew
- Working with nested/repeated fields in structured datasets
- Python environment troubleshooting in Jupyter

---

## Lab 3 — Vertex AI: Training and Serving a Custom Model

**Difficulty:** Advanced
**Tools:** Vertex AI, Docker, Google Container Registry, Cloud Storage, TensorFlow, Python

### What I Did
Built, containerized, and deployed a custom TensorFlow regression model on Vertex AI to predict automobile fuel efficiency (MPG) from the UCI Auto MPG dataset.

### Architecture

```
UCI Dataset → TensorFlow Model → Docker Container
     → Google Container Registry → Vertex AI Training Job
          → Cloud Storage (model artifacts)
               → Vertex AI Model Registry → Endpoint → Predictions
```

### Steps Completed

1. **Wrote a Dockerfile** using the Deep Learning Container TF Enterprise 2.3 base image
2. **Created a Cloud Storage bucket** in us-central1 for model artifact storage
3. **Wrote training code** in Python using TensorFlow/Keras — built a Sequential neural network with early stopping
4. **Built and tested Docker container** locally in Workbench
5. **Pushed container image** to Google Container Registry (`gcr.io/project-id/mpg:v1`)
6. **Launched custom training job** on Vertex AI using e2-standard-4 machine
7. **Deployed model endpoint** with pre-built TF 2.11 serving container
8. **Queried predictions** via Vertex AI Python SDK

### Model Details

| Parameter | Value |
|-----------|-------|
| Task | Regression (MPG prediction) |
| Architecture | Sequential Neural Network (64→64→1) |
| Optimizer | RMSprop (lr=0.001) |
| Loss function | Mean Squared Error |
| Training epochs | Up to 1000 with early stopping |
| Validation split | 20% |

### Skills Demonstrated
- Writing and building production Docker containers for ML
- Using Google Container Registry
- Launching and monitoring custom Vertex AI training jobs
- Deploying and serving ML models via Vertex AI endpoints
- End-to-end MLOps workflow on Google Cloud

---

## Technical Skills Summary

| Category | Technologies |
|----------|-------------|
| Cloud Platform | Google Cloud Platform (GCP) |
| ML Training | BigQuery ML, Vertex AI Custom Training |
| ML Validation | TensorFlow Data Validation (TFDV) |
| Containerization | Docker, Google Container Registry |
| Languages | Python, SQL |
| Libraries | TensorFlow, Keras, Pandas, NumPy, Apache Beam |
| Notebooks | JupyterLab, Vertex AI Workbench |
| Storage | Google Cloud Storage, BigQuery |
| Deployment | Vertex AI Endpoints, Model Registry |

---

## Certifications & Badges

These labs are part of the **Google Cloud Skills Boost** learning path. Completion badges can be verified at:
`https://www.cloudskillsboost.google/public_profiles/[your-profile-id]`

---

*All labs completed on Google Cloud Skills Boost (Qwiklabs) — March 2026*

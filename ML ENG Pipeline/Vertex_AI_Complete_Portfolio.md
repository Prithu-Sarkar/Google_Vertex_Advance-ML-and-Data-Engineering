# Google Vertex AI — Complete ML Engineering Portfolio

**Platform:** Google Cloud Skills Boost (Qwiklabs)
**Specialization:** Vertex AI & Machine Learning Engineering
**Completion Date:** March 2026

---

## Overview

This portfolio documents the completion of a comprehensive Google Cloud Vertex AI learning path, covering the full ML engineering lifecycle — from data validation and model training to distributed computing, custom containerization, and automated ML pipeline orchestration.

---

## Lab 1 — BigQuery ML: Ecommerce Purchase Prediction (Regression & Classification)

**Type:** Classification | **Tool:** BigQuery ML, SQL

### Objective
Predict which first-time ecommerce visitors would return and make a purchase using Google Analytics session data.

### Results

| Model | Features | ROC-AUC | Quality |
|-------|----------|---------|---------|
| Baseline `logistic_reg` | bounces, time on site | 0.72 | Decent |
| Improved `logistic_reg` | + device, source, geography, checkout progress | 0.91 | Good |

### Business Impact
- Targeting top 6% of predicted buyers captures ~50% of all future purchasers
- **9x marketing ROI improvement** over untargeted campaigns

### Key Skills
- BigQuery ML model training and evaluation in SQL
- Feature engineering for classification
- ROC-AUC interpretation and model comparison
- Batch prediction and probability scoring

---

## Lab 2 — Advanced Visualizations with TensorFlow Data Validation (TFDV)

**Type:** Data Validation | **Tool:** TFDV, Vertex AI Workbench, Apache Beam

### Objective
Validate, visualize, and monitor a taxi fare dataset for ML pipeline readiness using TensorFlow Data Validation.

### Workflow
1. Provisioned Vertex AI Workbench JupyterLab instance
2. Computed descriptive statistics with `tfdv.generate_statistics_from_dataframe()`
3. Visualized feature distributions interactively with `tfdv.visualize_statistics()`
4. Inferred data schema automatically with `tfdv.infer_schema()`
5. Detected anomalies, drift, and skew between train/eval splits
6. Froze schema for production pipeline use

### Key Skills
- ML data quality analysis and schema validation
- Detecting and resolving data drift and skew
- Production ML pipeline data monitoring
- JupyterLab environment configuration and dependency management

---

## Lab 3 — Vertex AI: Training and Serving a Custom Keras Model

**Type:** Custom Training & Serving | **Tool:** Vertex AI, TensorFlow/Keras, Docker, GCR

### Objective
Build, containerize, and deploy a custom TensorFlow Keras regression model on Vertex AI to predict automobile fuel efficiency (MPG).

### Model Architecture
```
Input (9 features) → Dense(64, relu) → Dense(64, relu) → Dense(1)
Optimizer: RMSprop | Loss: MSE | Callbacks: EarlyStopping
```

### Pipeline
```
UCI Dataset → Keras Model → Docker Container → Google Container Registry
    → Vertex AI Training Job → Cloud Storage → Model Registry → Endpoint
```

### Key Steps
- Wrote production `Dockerfile` using Deep Learning Container TF 2.3 base image
- Built and tested container locally before pushing to GCR
- Launched custom training job on Vertex AI (e2-standard-4)
- Deployed model to Vertex AI endpoint with TF 2.11 serving container
- Queried live predictions via Vertex AI Python SDK

### Key Skills
- Docker containerization for ML workloads
- Google Container Registry management
- Vertex AI custom training job configuration
- Model endpoint deployment and serving
- End-to-end MLOps on Google Cloud

---

## Lab 4 — Distributed Training with tf.distribute.Strategy

**Type:** Distributed Training | **Tool:** TensorFlow, Vertex AI, tf.distribute

### Objective
Scale TensorFlow model training across multiple processing units using the `tf.distribute.Strategy` API with minimal code changes.

### Strategies Explored

| Strategy | Use Case |
|----------|----------|
| `MirroredStrategy` | Multiple GPUs, single machine |
| `MultiWorkerMirroredStrategy` | Multiple machines + GPUs |
| `TPUStrategy` | Google Cloud TPUs |
| `ParameterServerStrategy` | Large-scale async training |

### Core Implementation
```python
strategy = tf.distribute.MirroredStrategy()
with strategy.scope():
    model = build_model()
    model.compile(optimizer='adam', loss='mse')
```

### Key Skills
- Distributed training configuration and execution
- Automatic gradient aggregation across devices
- Data sharding across multiple workers
- Scaling existing models with zero architecture changes

---

## Lab 5 — Running Pipelines on Vertex AI (Kubeflow ML Pipeline)

**Type:** ML Pipeline Orchestration | **Tool:** Vertex AI Pipelines, Kubeflow Pipeline SDK, Cloud Storage

### Objective
Design, configure, and execute an automated ML pipeline using the Kubeflow Pipeline SDK on Vertex AI's serverless pipeline infrastructure.

### Pipeline Architecture
```
Cloud Storage (JSON) → Vertex AI Pipelines
    → Step 1: concat (string concatenation)
    → Step 2: reverse (string reversal)
    → Output → Cloud Storage bucket
```

### Workflow Completed
1. Configured IAM — granted Storage Admin role to Compute Service Account
2. Created Cloud Storage bucket with `pipeline-input` and `pipeline-output` folders
3. Downloaded and configured `basic_pipeline.json` using `sed` for project-specific settings
4. Uploaded compiled pipeline to Cloud Storage
5. Launched pipeline run via Vertex AI Pipelines console
6. Monitored real-time execution graph — both steps completed successfully
7. Inspected individual Vertex AI Custom Jobs per pipeline step

### Execution Result

| Step | Status | Duration |
|------|--------|----------|
| concat | ✅ Succeeded | ~2 min |
| reverse | ✅ Succeeded | ~2 min |
| **Total** | **✅ Succeeded** | **~4 min** |

### Key Skills
- Kubeflow Pipeline SDK pipeline configuration
- Vertex AI Pipelines job submission and monitoring
- Cloud Storage integration for pipeline artifacts
- IAM role configuration for pipeline execution
- Pipeline execution graph analysis

---

## Technical Skills Summary

| Category | Technologies |
|----------|-------------|
| Cloud Platform | Google Cloud Platform (GCP) |
| ML Frameworks | TensorFlow, Keras, BigQuery ML |
| Data Validation | TensorFlow Data Validation (TFDV), Apache Beam |
| Distributed Training | tf.distribute.Strategy (Mirrored, MultiWorker, TPU) |
| Containerization | Docker, Google Container Registry |
| Pipeline Orchestration | Vertex AI Pipelines, Kubeflow Pipeline SDK |
| Languages | Python, SQL, Bash |
| Libraries | Pandas, NumPy, Scikit-learn |
| Notebooks | JupyterLab, Vertex AI Workbench |
| Storage & Data | BigQuery, Google Cloud Storage |
| Deployment | Vertex AI Endpoints, Model Registry |
| DevOps | Cloud Shell, IAM, gcloud CLI, gsutil |

---

## ML Engineering Lifecycle Coverage

```
Data Validation (TFDV)
        ↓
Model Development (Keras, BigQuery ML)
        ↓
Distributed Training (tf.distribute)
        ↓
Containerization (Docker, GCR)
        ↓
Cloud Training (Vertex AI Custom Jobs)
        ↓
Pipeline Orchestration (Kubeflow, Vertex AI Pipelines)
        ↓
Model Serving (Vertex AI Endpoints)
```

---

## Certifications & Badges

Completed as part of the **Google Cloud ML Engineering** learning path on Google Cloud Skills Boost.

Profile: `https://www.cloudskillsboost.google/public_profiles/[your-profile-id]`

---

*All labs completed on Google Cloud Skills Boost — March 2026*

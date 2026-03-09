# Keras for Text Classification using Vertex AI

## Overview
Built and deployed a **text classification model using Keras** on **Google Cloud's Vertex AI** platform — combining the simplicity of Keras with the scalability of managed cloud ML infrastructure.

---

## Key Concepts

### Vertex AI
- Google Cloud's unified ML platform for building, deploying, and scaling models
- Handles infrastructure, training jobs, and model serving
- Integrates natively with TensorFlow/Keras

### Why Vertex AI for Text Classification?
| Benefit | Detail |
|---|---|
| Managed Training | No server setup — just submit a training job |
| Scalable | Handles large datasets with distributed training |
| MLOps Ready | Built-in experiment tracking, model registry, endpoints |

---

## Workflow

1. **Prepare Data** — Tokenize and preprocess text data
2. **Build Keras Model** — Embedding + LSTM/Dense layers
3. **Package Training Script** — Wrap model code for Vertex AI
4. **Submit Training Job** — Launch on Vertex AI with defined compute resources
5. **Deploy Model** — Register model and create a prediction endpoint
6. **Run Predictions** — Send text input, receive classification output

---

## Model Architecture

```
Input (tokenized text)
        ↓
Embedding Layer
        ↓
LSTM / Dense Layers
        ↓
Output Layer (Softmax)   ← one node per class
```

---

## Vertex AI Training Job

```python
from google.cloud import aiplatform

aiplatform.init(project=PROJECT_ID, location=REGION)

job = aiplatform.CustomTrainingJob(
    display_name="keras-text-classification",
    script_path="trainer/task.py",
    container_uri="us-docker.pkg.dev/vertex-ai/training/tf-cpu.2-8:latest",
)

model = job.run(
    model_display_name="text-classifier",
    args=["--epochs=10", "--batch_size=32"],
)
```

---

## Tools & Services
- **Keras / TensorFlow** — model building
- **Google Cloud Vertex AI** — managed training & deployment
- **Google Cloud Storage (GCS)** — data and model artifact storage
- **Vertex AI Endpoints** — online prediction serving

---

## Results
- Successfully trained a Keras text classifier via a Vertex AI custom training job
- Deployed model to a Vertex AI endpoint for real-time predictions
- Demonstrated end-to-end MLOps pipeline from training to serving

---

## Key Takeaway
> Vertex AI removes infrastructure complexity, letting you focus on model development while gaining enterprise-grade scalability, deployment, and monitoring for Keras text classifiers.

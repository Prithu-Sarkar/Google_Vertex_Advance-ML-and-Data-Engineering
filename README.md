# 🤖 Google Vertex AI & Advanced ML Portfolio

> **Prithu Sarkar** | MLOps & Advanced ML Engineering | IIT Guwahati  
> Hands-on portfolio covering Computer Vision, NLP, Recommendation Systems, ML Pipelines, and Full-Stack GCP ML Engineering using Google Cloud Vertex AI.

[![Vertex AI](https://img.shields.io/badge/Google-Vertex_AI-blue?logo=googlecloud)](https://cloud.google.com/vertex-ai)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)](https://tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-Deep_Learning-red?logo=keras)](https://keras.io/)
[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)](https://python.org/)
[![BigQuery](https://img.shields.io/badge/BigQuery-ML-blue?logo=googlebigquery)](https://cloud.google.com/bigquery)

---

## 📁 Project Index

| # | Project | Key Technologies | Focus Area |
|---|---------|-----------------|------------|
| 1 | [Computer Vision](#1-computer-vision) | Vertex AI, AutoML, TF, CNN | Image Classification & CV |
| 2 | [NLP & Text Classification](#2-nlp--text-classification) | Keras, TF-Hub, Encoder-Decoder | Natural Language Processing |
| 3 | [Recommendation System](#3-recommendation-system) | ALS, BQML, Content-Based | ML Recommender Systems |
| 4 | [ML Engineering Pipeline](#4-ml-engineering-pipeline) | Vertex AI Pipelines, TFDV, Docker | MLOps & Pipeline Orchestration |
| 5 | [Full Stack Google Advanced ML](#5-full-stack-google-advanced-ml) | GCP, Spark, Airflow, Dataflow | End-to-End ML Engineering |

---

## 1. Computer Vision

**Goal:** Build, train, and deploy image classification models using TensorFlow and Google Cloud Vertex AI — from linear baselines to advanced CNN architectures.

### Projects Completed

#### 🔹 Image Classification — Linear to DNN
- Built a progression of models: linear → neural network → deep neural network
- Applied to standard image datasets to benchmark model complexity vs accuracy

#### 🔹 Data Augmentation for Image Classification
- Implemented data augmentation techniques (flips, rotations, zoom) to improve generalization
- Reduced overfitting significantly on small datasets

#### 🔹 Dropout & Batch Normalization
- Applied Dropout and Batch Normalization layers to stabilize and regularize CNN training
- Analyzed the impact on training stability and validation accuracy

#### 🔹 Pre-built TF Container on Vertex AI
- Deployed a TensorFlow model using Vertex AI's pre-built training containers
- Managed model artifacts on GCS and monitored training jobs via Vertex AI UI

#### 🔹 AutoML Vision — Damaged Car Parts
- Used **AutoML Vision** to train a custom image classifier for damaged car parts detection
- Zero-code model training with enterprise-grade performance

#### 🔹 Cloud Vision API
- Integrated Google Cloud Vision API for label detection, OCR, and object localization
- Built an OCR + Translation pipeline using Vision API and Translation API

#### 🔹 Distributed Training
- Implemented distributed training using `tf.distribute.MirroredStrategy`
- Scaled training across multiple GPUs on Vertex AI

#### 🔹 MNIST on Vertex AI
- Trained MNIST classifier on Vertex AI with full experiment tracking

**Tech Stack:** `TensorFlow` `Keras` `Vertex AI` `AutoML Vision` `Cloud Vision API` `GCS` `Python`

**Key Skills:** CNN design, transfer learning, data augmentation, distributed training, AutoML, cloud model deployment

---

## 2. NLP & Text Classification

**Goal:** Build NLP models for text classification using reusable embeddings, Keras, and sequence-to-sequence architectures — deployed on Vertex AI.

### Projects Completed

#### 🔹 Text Classification with Reusable Embeddings
- Used **pre-trained TF-Hub embeddings** (`google/nnlm-en-dim50`) for text classification
- Demonstrated transfer learning for NLP with minimal labeled data
- Fine-tuned embedding layer to improve classification accuracy

#### 🔹 Keras Text Classification on Vertex AI
- Packaged a Keras NLP model as a **Vertex AI Custom Training Job**
- Submitted training jobs with defined compute resources (CPU/GPU)
- Deployed trained model to a **Vertex AI Endpoint** for real-time predictions
- Demonstrated full end-to-end MLOps pipeline from training to serving

#### 🔹 RNN Encoder-Decoder (Seq2Seq)
- Implemented an **Encoder-Decoder architecture** for sequence-to-sequence tasks
- Encoder compresses input sequences into a context vector
- Decoder generates output token-by-token using **Teacher Forcing**
- Explored attention mechanism to handle long-range dependencies

**Tech Stack:** `Keras` `TensorFlow Hub` `Vertex AI` `LSTM` `GRU` `Python` `GCS`

**Key Skills:** Transfer learning for NLP, TF-Hub embeddings, Seq2Seq modeling, attention mechanism, Vertex AI deployment, MLOps

---

## 3. Recommendation System

**Goal:** Build hybrid recommendation systems combining collaborative filtering, content-based filtering, and BigQuery ML.

### Projects Completed

#### 🔹 Content-Based Filtering (By Hand)
- Built a content-based recommender from scratch using feature similarity
- Computed item embeddings and user profiles manually
- Demonstrated cold-start advantage of content-based systems

#### 🔹 ALS + BQML Hybrid Recommender
- Implemented **Alternating Least Squares (ALS)** for collaborative filtering
- Integrated with **BigQuery ML (BQML)** for scalable matrix factorization
- Built a **hybrid recommender** combining content-based + collaborative filtering
- Analyzed embedding table sizes: users×k and items×k memory planning

**Tech Stack:** `BigQuery ML` `ALS` `Python` `TensorFlow` `Pandas` `NumPy`

**Key Skills:** Collaborative filtering, content-based filtering, ALS/WALS, hybrid recommendation design, BQML, embedding space analysis

---

## 4. ML Engineering Pipeline

**Goal:** Build production-grade ML pipelines on Vertex AI with data validation, model training, and containerized deployment.

### Projects Completed

#### 🔹 Vertex AI Pipelines
- Built end-to-end ML pipelines using **Vertex AI Pipelines (Kubeflow)**
- Defined pipeline components for data ingestion, preprocessing, training, evaluation, and deployment
- Monitored pipeline runs via Vertex AI UI

#### 🔹 TensorFlow Data Validation (TFDV)
- Used **TFDV** for automated schema inference and data quality checks
- Detected anomalies in taxi fare and spending datasets
- Generated statistics and validated against expected schema

#### 🔹 Keras Model Training
- Built and trained a Keras model as part of a larger ML pipeline
- Integrated model checkpointing and TensorBoard logging

#### 🔹 Dockerized Training
- Containerized training scripts using **Docker**
- Pushed custom training container to Google Container Registry (GCR)
- Launched containerized training jobs on Vertex AI

**Tech Stack:** `Vertex AI Pipelines` `TFDV` `Keras` `Docker` `GCR` `GCS` `Python` `Kubeflow`

**Key Skills:** Pipeline orchestration, data validation, schema management, containerized ML, Vertex AI MLOps, TFDV anomaly detection

---

## 5. Full Stack Google Advanced ML

**Goal:** Comprehensive hands-on coverage of the entire Google Cloud ML ecosystem — from data engineering to model deployment — using the official `training-data-analyst` repository from Google Cloud Platform.

### Areas Covered

#### 🔹 BigQuery ML & Data Science
- Ran ML models directly in BigQuery using SQL
- Baby weight prediction, online predictions, taxi fare modeling

#### 🔹 Apache Beam & Dataflow
- Built batch and streaming data pipelines using Apache Beam on Cloud Dataflow
- Tweet NLP pipeline, data enrichment, data lake to mart transformations

#### 🔹 Apache Airflow & Cloud Composer
- Orchestrated ML pipelines using Cloud Composer (managed Airflow)
- Chicago taxi fare ML DAG, BigQuery example DAGs, subdag patterns

#### 🔹 TensorFlow Extended (TFX)
- Full TFX pipeline: data validation → transform → train → evaluate → deploy
- Used `tf.Transform` for feature engineering at scale

#### 🔹 Fast & Lean Data Science (TPU/GPU)
- Trained models on **TPUs** using `tf.data` for high-performance input pipelines
- Keras Flowers transfer learning, MNIST on TPU, LSTM on TPU

#### 🔹 Time Series & Forecasting
- ARIMA, RNN-based time series models, GCP forecasting pipelines
- Scalable time series processing with Cloud ML Engine

#### 🔹 Reinforcement Learning on GCP
- Implemented DQN (Deep Q-Network) for Breakout game on GCP
- Policy gradient methods for CartPole

#### 🔹 Natural Language & Text
- Text classification with TF estimators
- Translation with Tensor2Tensor (T2T)
- Speech and language API integrations

#### 🔹 Explainable AI
- Integrated Gradients for model interpretability
- AI Explanations on Cloud AI Platform

#### 🔹 Computer Vision (Advanced)
- Lightning strike prediction using GOES-16 satellite data
- NCAA bracket feature engineering
- YouTube-8M video classification (frame-level and video-level)

#### 🔹 Developing Apps on GCP
- Full-stack Python quiz app across App Engine, Cloud Storage, Datastore, Firebase, Kubernetes Engine, Cloud Spanner, Pub/Sub

**Tech Stack:** `BigQuery ML` `Cloud Dataflow` `Apache Beam` `Cloud Composer` `TFX` `TPU` `Keras` `TensorFlow` `Cloud AI Platform` `Vertex AI` `Pub/Sub` `Spanner` `App Engine` `Kubernetes Engine` `Docker`

---

## 🛠️ Full Tech Stack

### Google Cloud Platform
`Vertex AI` `BigQuery ML` `Cloud Dataflow` `Cloud Composer` `Cloud Vision API` `AutoML Vision` `App Engine` `Kubernetes Engine` `Cloud Spanner` `Pub/Sub` `GCS` `GCR`

### ML & Deep Learning
`TensorFlow 2.x` `Keras` `TF-Hub` `TFX` `TFDV` `tf.distribute` `TPU Training` `TF Estimators`

### Data Engineering
`Apache Beam` `Apache Spark` `Apache Airflow` `BigQuery` `Dataflow`

### MLOps & Infrastructure
`Vertex AI Pipelines` `Kubeflow` `Docker` `Git` `Cloud Build`

### Programming
`Python` `SQL` `Bash` `YAML`

---

## 📊 Skills Summary

```
Computer Vision          ████████████████████  CNN, AutoML, Vertex AI, Distributed Training
NLP & Text               ████████████████░░░░  Embeddings, Seq2Seq, Keras, Vertex AI
Recommendation Systems   ███████████████░░░░░  ALS, BQML, Hybrid, Content-Based
ML Pipelines (MLOps)     ████████████████░░░░  Vertex AI Pipelines, TFDV, Docker, Kubeflow
BigQuery ML              ████████████████░░░░  SQL ML, Online Predictions, Forecasting
Data Engineering         ███████████████░░░░░  Beam, Dataflow, Composer, Airflow
TPU/GPU Training         ████████████░░░░░░░░  Fast & Lean, tf.data, TFRecords
Explainable AI           ████████████░░░░░░░░  Integrated Gradients, AI Explanations
```

---



*Portfolio actively maintained and updated as new projects are completed.*  
🔗 [GitHub Repository](https://github.com/Prithu-Sarkar/Google_Vertex_Advance-ML-and-Data-Engineering)

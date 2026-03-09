# Vertex AI AutoML Vision — Damaged Car Parts Classifier

**Platform:** Google Cloud Skills Boost (Qwiklabs)
**Lab:** Identifying Damaged Car Parts with Vertex AI AutoML Vision
**Completion Date:** March 2026

---

## Overview

Built an image classification model using Vertex AI AutoML Vision to identify five categories of damaged car parts — no model code required. Trained on 100 labeled images and validated predictions via a hosted proxy endpoint.

---

## Architecture

```
Labeled Images (Cloud Storage)
        ↓
Vertex AI Managed Dataset (Single-label Classification)
        ↓
AutoML Training (8 node hours)
        ↓
Deployed Model Endpoint
        ↓
Prediction via REST API (curl + Base64 JSON payload)
```

---

## Infrastructure

| Resource | Detail |
|----------|--------|
| Cloud Storage Bucket | `gs://qwiklabs-gcp-04-9cbf19ec217b` (europe-west4) |
| Dataset | `damaged_car_parts` — 100 images, 5 labels |
| Model | `damaged_car_parts_model` — AutoML, 8 node hours |
| Prediction Endpoint | AutoML Proxy via Cloud Run (us-central1) |

---

## Dataset

5 damaged car part categories, 20 images each:

| Label | Images |
|-------|--------|
| bumper | 20 |
| engine_compartment | 20 |
| hood | 20 |
| lateral | 20 |
| windshield | 20 |

CSV metadata file updated with bucket path and imported via Vertex AI managed dataset.

---

## Prediction Results

Tested against the hosted pre-trained model via REST API using Base64-encoded image payloads:

| Image | Predicted Label | Confidence |
|-------|----------------|------------|
| bumper.jpg | bumper | 95.2% ✅ |
| engine.jpg | engine_compartment | 98.5% ✅ |
| hood.jpg | hood | 96.2% ✅ |

---

## Key Commands

```bash
# Set up bucket and upload images
export BUCKET=$DEVSHELL_PROJECT_ID
gcloud storage buckets create gs://${BUCKET} -c standard -l europe-west4
gcloud storage cp -r car_damage_lab_images/* gs://${BUCKET}

# Update and upload CSV metadata
gcloud storage cp gs://car_damage_lab_metadata/data.csv .
sed -i -e "s/car_damage_lab_images/${BUCKET}/g" ./data.csv
gcloud storage cp ./data.csv gs://${BUCKET}

# Run prediction
curl -X POST -H "Content-Type: application/json" \
  $AUTOML_PROXY/v1 -d "@payload.json"
```

---

## Skills Demonstrated

- Vertex AI AutoML Vision for image classification
- Cloud Storage bucket setup and image organization
- Managed dataset creation and CSV-based image import
- AutoML model training configuration
- REST API predictions with Base64-encoded image payloads
- Cloud Run proxy endpoint integration

---

*Completed on Google Cloud Skills Boost — March 2026*

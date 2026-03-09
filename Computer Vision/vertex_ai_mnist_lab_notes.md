# Classifying Images with Pre-built TF Container on Vertex AI — Lab Notes

## Setup & Common Fixes

- **Region**: Always use `europe-west4` throughout the lab
- **GCS Bucket**: Must be created in `europe-west4` (not `us-central1`)
- **Environment variables**: Set before running training cells

```python
REGION = "europe-west4"
%env REGION=europe-west4
%env BUCKET=<your-project-id>
```

---

## Task Checklist

| Task | Notes |
|------|-------|
| Create GCS bucket | Region: `europe-west4` |
| Launch Workbench | Region: `europe-west4`, Zone: `europe-west4-a` |
| Clone repo | `git clone https://github.com/GoogleCloudPlatform/training-data-analyst` |
| Train locally | Requires `task.py` — run `%%writefile` cell first |
| Package & upload | `python setup.py sdist`, then `gcloud storage cp` to bucket |
| Submit Vertex AI job | Use `gcloud ai custom-jobs create` |
| Deploy model | Upload model → create endpoint → deploy |
| Predict | Use `gcloud ai endpoints predict` with `test.json` |

---

## Key Commands

### Create Bucket
```bash
gcloud storage buckets create gs://${BUCKET} --location=europe-west4
```

### Train Locally
```bash
python3 -m mnist_models.trainer.task \
    --job-dir=$JOB_DIR \
    --epochs=5 \
    --steps_per_epoch=50 \
    --model_type=$MODEL_TYPE
```

### Package & Upload
```bash
cd mnist_models && python ./setup.py sdist --formats=gztar
gcloud storage cp mnist_models/dist/mnist_trainer-0.1.tar.gz gs://${BUCKET}/mnist/
```

### Submit Cloud Training Job
```bash
gcloud ai custom-jobs create \
  --region=${REGION} \
  --display-name=$JOB_NAME \
  --python-package-uris=gs://${BUCKET}/mnist/mnist_trainer-0.1.tar.gz \
  --worker-pool-spec="machine-type=n1-standard-4,replica-count=1,\
executor-image-uri=us-docker.pkg.dev/vertex-ai/training/tf-cpu.2-3:latest,\
python-module=trainer.task" \
  --args="--job-dir=$JOB_DIR,--model_type=$MODEL_TYPE"
```

### Check Job Status
```bash
gcloud ai custom-jobs list --region=europe-west4
```
Or monitor at: **Vertex AI → Training → Custom Jobs** in Cloud Console.

### Deploy Model to Endpoint
```bash
# Upload model
MODEL_RESOURCENAME=$(gcloud ai models upload \
    --region=$REGION \
    --display-name=$MODEL_DISPLAYNAME \
    --container-image-uri="us-docker.pkg.dev/vertex-ai/prediction/tf2-cpu.2-3:latest" \
    --artifact-uri=${JOB_DIR}keras_export \
    --format="value(model)")

# Create endpoint
ENDPOINT_RESOURCENAME=$(gcloud ai endpoints create \
  --region=$REGION \
  --display-name=$ENDPOINT_DISPLAYNAME \
  --format="value(name)")

# Deploy
gcloud ai endpoints deploy-model $ENDPOINT_RESOURCENAME \
  --region=$REGION \
  --model=$MODEL_RESOURCENAME \
  --machine-type=n1-standard-2 \
  --min-replica-count=1 \
  --max-replica-count=1 \
  --traffic-split=0=100
```

### Predict
```bash
gcloud ai endpoints predict $ENDPOINT_RESOURCENAME \
    --region=$REGION \
    --json-request=test.json
```

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| `No module named mnist_models.trainer.task` | Run the `%%writefile mnist_models/trainer/task.py` cell first |
| `HTTPError 412: violates constraint resourceLocations` | Use `--location=europe-west4` for bucket |
| `REGION not set` — passes literal word "Region" | Run `%env REGION=europe-west4` |
| `keras_export` folder not found | Job hasn't finished yet — wait for `JOB_STATE_SUCCEEDED` |
| Wrong JOB_DIR timestamp | Check bucket with `gcloud storage ls gs://${BUCKET}/` and update `%env JOB_DIR=...` |

---

## Timing Reference

| Step | Approx. Time |
|------|-------------|
| Vertex AI job pending | 5–10 min |
| Vertex AI job training | 5–10 min |
| Model upload | 2–3 min |
| Endpoint creation | 5–10 min |
| Model deployment | 10–15 min |

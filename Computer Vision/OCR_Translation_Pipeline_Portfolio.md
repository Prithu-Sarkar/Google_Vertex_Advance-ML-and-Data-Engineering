# Google Cloud Vision API — OCR & Multi-Language Translation Pipeline

**Platform:** Google Cloud Skills Boost (Qwiklabs)
**Lab:** Extracting Text from Images using the Google Cloud Vision API
**Completion Date:** March 2026

---

## Overview

Built a fully automated serverless pipeline that extracts text from images using the Cloud Vision API and translates it into multiple languages using the Cloud Translation API — all orchestrated through Cloud Functions and Pub/Sub messaging.

---

## Architecture

```
Image Upload (Cloud Storage)
        ↓
Cloud Function: ocr-extract
(Vision API → text extraction + language detection)
        ↓
Pub/Sub: translate_topic
        ↓
Cloud Function: ocr-translate
(Translation API → 4 languages)
        ↓
Pub/Sub: result_topic
        ↓
Cloud Function: ocr-save
        ↓
Result Files (Cloud Storage .txt per language)
```

---

## Infrastructure Created

| Resource | Name | Purpose |
|----------|------|---------|
| Storage Bucket | `image_bucket_[project-id]` | Stores input images |
| Storage Bucket | `result_bucket_[project-id]` | Stores translated text output |
| Pub/Sub Topic | `translate_topic` | Queues translation jobs |
| Pub/Sub Topic | `result_topic` | Queues save jobs |
| Cloud Function | `ocr-extract` | Triggered by image upload |
| Cloud Function | `ocr-translate` | Triggered by translate_topic |
| Cloud Function | `ocr-save` | Triggered by result_topic |

---

## Cloud Functions Detail

### 1. `ocr-extract` — Image Processing
- **Trigger:** Cloud Storage bucket upload
- **Runtime:** Python 3.12, europe-west4
- **Logic:** Calls Vision API `text_detection()` → detects source language → publishes to `translate_topic` for each target language
- **Targets:** Spanish, English, French, Japanese

### 2. `ocr-translate` — Text Translation
- **Trigger:** Pub/Sub `translate_topic`
- **Runtime:** Python 3.12, europe-west4
- **Logic:** Calls Translation API → translates text to target language → publishes result to `result_topic`

### 3. `ocr-save` — Save Results
- **Trigger:** Pub/Sub `result_topic`
- **Runtime:** Python 3.12, europe-west4
- **Logic:** Receives translated text → saves as `.txt` file to result Cloud Storage bucket

---

## Results

Uploaded `menu.jpg` — the pipeline automatically produced:

| File | Language |
|------|---------|
| `menu.jpg_en.txt` | English ✅ |
| `menu.jpg_es.txt` | Spanish ✅ |
| `menu.jpg_fr.txt` | French ✅ |
| `menu.jpg_ja.txt` | Japanese ✅ |

---

## Key Code Concepts

```python
# Vision API text extraction
image = vision.Image(source=vision.ImageSource(gcs_image_uri=f"gs://{bucket}/{filename}"))
text_detection_response = vision_client.text_detection(image=image)
annotations = text_detection_response.text_annotations
text = annotations[0].description

# Language detection
detect_language_response = translate_client.detect_language(text)
src_lang = detect_language_response["language"]

# Translation
translated_text = translate_client.translate(
    text, target_language=target_lang, source_language=src_lang)

# Pub/Sub publishing
message_data = json.dumps(message).encode("utf-8")
future = publisher.publish(topic_path, data=message_data)
```

---

## IAM Permissions Configured

- `roles/pubsub.publisher` → Cloud Storage service agent
- `roles/eventarc.serviceAgent` → Eventarc service account
- `roles/storage.admin` → Eventarc service account
- `roles/run.invoker` → Compute service account

---

## Skills Demonstrated

- Serverless event-driven architecture on Google Cloud
- Cloud Functions (Gen2) deployment with Pub/Sub and Storage triggers
- Cloud Vision API for OCR and text extraction
- Cloud Translation API for multi-language translation
- Pub/Sub messaging for async pipeline orchestration
- IAM role configuration for cross-service permissions
- Cloud Storage lifecycle management
- Python 3.12 serverless function development

---

*Completed on Google Cloud Skills Boost — March 2026*

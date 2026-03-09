# Google Cloud Vision API — Image Analysis Portfolio

**Platform:** Google Cloud Skills Boost (Qwiklabs)
**Lab:** Detecting Labels, Faces, and Landmarks in Images with the Cloud Vision API
**Completion Date:** March 2026

---

## Overview

This lab demonstrates how to use the Google Cloud Vision API to analyze images using REST API calls. The Vision API uses machine learning models to understand the content of images — identifying objects, faces, landmarks, and web references with high accuracy.

---

## Architecture

```
Image (Cloud Storage) → REST API Request (JSON)
    → Cloud Vision API → Annotated Response (JSON)
```

---

## Tasks Completed

### Task 1 — API Key & Authentication
- Created a Vision API key via APIs & Services → Credentials
- Configured API key as environment variable in Cloud Shell
- Enabled secure API authentication for all subsequent requests

### Task 2 — Cloud Storage Setup
- Created a regional Cloud Storage bucket in `us-central1`
- Configured Fine-grained access control
- Uploaded images and set public read permissions using `gsutil acl`

---

## Detection Methods Demonstrated

### 1. Label Detection
**Image:** Powdered sugar donuts (beignets)

| Label | Confidence |
|-------|-----------|
| Food | 97.9% |
| Powdered sugar | 92.7% |
| Ingredient | 92.5% |
| Fried food | 88.6% |
| Fried dough | 80.2% |
| Beignet | 72.3% |

**Key insight:** The API correctly identified the specific type of donut (beignet) with high confidence, along with ingredient and preparation method.

---

### 2. Web Detection
**Image:** Same donut image

Returned rich web intelligence including:
- **Web entities** — related concepts found across the web (Google Cloud, Computer Vision, Machine Learning)
- **Full matching images** — exact copies of the image found online
- **Pages with matching images** — websites using this image
- **Visually similar images** — reverse image search results from National Geographic, Instagram, TikTok etc.
- **Best guess label** — top-level description of image content

**Key insight:** Web Detection goes beyond image content — it connects images to their broader internet context and usage.

---

### 3. Face Detection
**Image:** Group selfie with multiple people

Returned for each detected face:
- `boundingPoly` — x,y coordinates of face location in image
- `fdBoundingPoly` — tighter bounding box focused on skin area
- `landmarks` — 3D coordinates (x,y,z) of facial features (eyes, nose, mouth etc.)
- **Emotion likelihood scores:**
  - `joyLikelihood`: LIKELY
  - `sorrowLikelihood`: VERY_UNLIKELY
  - `angerLikelihood`: VERY_UNLIKELY
  - `surpriseLikelihood`: VERY_UNLIKELY
- `headwearLikelihood`: VERY_LIKELY
- `detectionConfidence`: 0.72

**Key insight:** Face Detection returns not just face location but full emotional analysis and 3D facial landmark mapping.

---

### 4. Landmark Detection
**Image:** City skyline (Boston)

Returned:
- **Landmark name** — correctly identified the city
- **Confidence score** — 0.79
- **Bounding polygon** — location of landmark within the image
- **GPS coordinates** — exact latitude/longitude of the landmark

**Key insight:** Landmark Detection can identify both famous and obscure locations and return precise geographic coordinates.

---

## API Request Structure

All requests follow this JSON pattern:
```json
{
  "requests": [{
    "image": {
      "source": {
        "gcsImageUri": "gs://bucket-name/image.png"
      }
    },
    "features": [{
      "type": "DETECTION_TYPE",
      "maxResults": 10
    }]
  }]
}
```

Called via:
```bash
curl -s -X POST -H "Content-Type: application/json" \
  --data-binary @request.json \
  https://vision.googleapis.com/v1/images:annotate?key=${API_KEY}
```

---

## Additional Vision API Capabilities

| Method | Description |
|--------|-------------|
| Logo Detection | Identifies brand logos and their location |
| Safe Search Detection | Flags adult, violent, medical, or spoof content |
| Text Detection (OCR) | Extracts text from images, identifies language |

---

## Skills Demonstrated

- Google Cloud Vision API integration via REST
- Cloud Storage bucket creation and access control configuration
- API key generation and secure environment variable management
- JSON request construction for multiple detection types
- Parsing and interpreting Vision API responses
- Image analysis for labels, faces, landmarks, and web context
- Cloud Shell command line operations (`curl`, `gsutil`, `export`)

---

*Completed on Google Cloud Skills Boost — March 2026*

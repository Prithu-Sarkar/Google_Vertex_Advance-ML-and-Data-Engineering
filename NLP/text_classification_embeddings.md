# Text Classification Using Reusable Embeddings

## Overview
Built a text classification model using **pre-trained TF-Hub embeddings** to classify text data — demonstrating how reusable embeddings enable fast, accurate NLP without training from scratch.

---

## Key Concepts

### What are Reusable Embeddings?
- Pre-trained vector representations of text (words/sentences) from large corpora
- Sourced from **TensorFlow Hub (TF-Hub)** — a repository of reusable ML modules
- Transfer learning for NLP: leverage existing knowledge, fine-tune for your task

### Why Reusable Embeddings?
| Benefit | Detail |
|---|---|
| Less data needed | Pre-trained on massive corpora |
| Faster training | Only fine-tune the classification head |
| Better generalization | Rich semantic representations out-of-the-box |

---

## Workflow

1. **Load Data** — Text dataset with labeled categories
2. **Load TF-Hub Embedding Module** — e.g., `google/nnlm-en-dim50`
3. **Build Model**
   - Embedding layer (from TF-Hub, frozen or trainable)
   - Dense layers for classification
4. **Compile & Train** — `adam` optimizer, `sparse_categorical_crossentropy` loss
5. **Evaluate** — Accuracy on test set

---

## Model Architecture

```
Input (raw text)
      ↓
TF-Hub Embedding Layer   ← pre-trained, reusable
      ↓
Dense Layer (ReLU)
      ↓
Output Layer (Softmax)   ← one node per class
```

---

## Tools & Libraries
- **TensorFlow / Keras** — model building and training
- **TensorFlow Hub** — pre-trained embedding modules
- **NumPy / Pandas** — data handling

---

## Results
- Achieved strong classification accuracy with minimal training
- Demonstrated that frozen pre-trained embeddings alone provide a solid baseline
- Fine-tuning the embedding layer further improved performance

---

## Key Takeaway
> Reusable embeddings from TF-Hub allow you to build powerful text classifiers quickly — even with limited labeled data — by leveraging transfer learning.

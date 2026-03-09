# Encoder-Decoder Architecture

## Overview
Implemented an **Encoder-Decoder (Seq2Seq) model** — a foundational architecture for sequence-to-sequence tasks such as machine translation, text summarization, and question answering.

---

## Key Concepts

### What is an Encoder-Decoder?
A neural network architecture composed of two parts:
- **Encoder** — reads and compresses the input sequence into a fixed-length **context vector**
- **Decoder** — takes the context vector and generates the output sequence token by token

```
Input Sequence  →  [ Encoder ]  →  Context Vector  →  [ Decoder ]  →  Output Sequence
```

### Common Use Cases
| Task | Input | Output |
|---|---|---|
| Machine Translation | English sentence | French sentence |
| Summarization | Long article | Short summary |
| Chatbot | User message | Bot response |
| Code Generation | Natural language | Code snippet |

---

## Architecture Deep Dive

### Encoder
- Processes input tokens sequentially
- Final hidden state = **context vector** (bottleneck representation)
- Typically an **LSTM or GRU**

### Decoder
- Initialized with the encoder's context vector
- Generates output one token at a time
- Each output token feeds back as input to the next step (**autoregressive**)

### With Attention Mechanism
- Overcomes the fixed-size context vector bottleneck
- Decoder can "attend" to all encoder hidden states at each decoding step
- Dramatically improves performance on long sequences

```
Encoder Hidden States  →  Attention Weights  →  Context at each step  →  Decoder
```

---

## Model Architecture (Keras)

```python
# Encoder
encoder_inputs = Input(shape=(None,))
encoder_embedding = Embedding(vocab_size, embedding_dim)(encoder_inputs)
encoder_outputs, state_h, state_c = LSTM(units, return_state=True)(encoder_embedding)
encoder_states = [state_h, state_c]

# Decoder
decoder_inputs = Input(shape=(None,))
decoder_embedding = Embedding(vocab_size, embedding_dim)(decoder_inputs)
decoder_lstm = LSTM(units, return_sequences=True, return_state=True)
decoder_outputs, _, _ = decoder_lstm(decoder_embedding, initial_state=encoder_states)
decoder_dense = Dense(vocab_size, activation='softmax')
output = decoder_dense(decoder_outputs)
```

---

## Training Strategy

- **Teacher Forcing** — feed ground truth token as decoder input at each step during training (speeds up convergence)
- **Loss** — sparse categorical crossentropy over output vocabulary
- **Optimizer** — Adam

---

## Tools & Libraries
- **TensorFlow / Keras** — model building and training
- **NumPy** — data preprocessing
- **Tokenizer** — text-to-sequence conversion

---

## Results
- Successfully built and trained a Seq2Seq encoder-decoder model
- Model learned to map input sequences to output sequences
- Demonstrated how attention improves alignment between input and output

---

## Key Takeaway
> The Encoder-Decoder architecture is the backbone of modern NLP. By compressing input into a context vector and decoding it step-by-step, it enables powerful sequence-to-sequence transformations — and with attention, it scales to complex, long-range language tasks.

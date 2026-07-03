# 🌏 Multilingual Neural Machine Translation (NMT)
### English → Hindi & Bengali Translation using Transformer Architectures

## 📌 Project Overview

This project develops a **multilingual Neural Machine Translation (NMT) system** capable of translating **English sentences into Hindi and Bengali**. The work explores the evolution of sequence-to-sequence architectures, progressing from traditional recurrent models to modern Transformer-based architectures.

The primary objective is to build an **end-to-end machine translation system trained entirely from scratch**, without using any pre-trained language models.

---

## 🎯 Problem Statement

Given an input sentence in **English**, generate its corresponding translation in either:

- Hindi (Devanagari script)
- Bengali (Bengali script)

### Constraints
- Model must be trained from scratch
- No pre-trained language models allowed
- Only static embeddings permitted (Word2Vec, GloVe, FastText)

---

## 📊 Dataset Analysis

### Training Corpus

| Language | Samples | Percentage |
|----------|----------|------------|
| Hindi | 80,797 | 54% |
| Bengali | 68,849 | 46% |
| Total | 149,646 | 100% |

### Sentence Statistics

| Language | Mean | Median | Std |
|-----------|------|--------|-----|
| English | 16.96 | 16 | 8.96 |
| Hindi | 18.93 | 17 | 10.75 |
| Bengali | 14.27 | 13 | 7.21 |

### Vocabulary Statistics

| Language | Unique Words | Tokens | Tokens/Type |
|-----------|-------------|---------|------------|
| English | 69,833 | 2.48M | 35.5 |
| Hindi | 12,125 | 2.72M | 224.1 |
| Bengali | 11,841 | 2.32M | 195.8 |

---

## 🏗️ Model Evolution

### Week 1: LSTM + Bahdanau Attention
- 2-layer LSTM encoder
- Attention-based decoder
- Separate models for Hindi and Bengali

### Week 2: Bidirectional LSTM
- Bidirectional encoder
- Improved context modeling
- Increased complexity with limited gains

### Week 3: Transformer
- Full Transformer encoder-decoder
- Multilingual shared model
- Best overall performance

---

## 🚀 Final Transformer Architecture

| Component | Configuration |
|-----------|--------------|
| Encoder Layers | 4 |
| Decoder Layers | 4 |
| Hidden Dimension | 512 |
| Attention Heads | 8 |
| Feed Forward | 2048 |
| Dropout | 0.1 |
| Activation | GELU |
| Maximum Length | 512 |
| Parameters | ~47.5M |

---

## 🌍 Multilingual Control

Language-specific tokens are used:

```
<s> <2hi> Hello world
<s> <2bn> Hello world
```

allowing a single Transformer model to translate into multiple languages.

---

## 🎯 Training

- Cross Entropy Loss
- Label Smoothing (ε = 0.1)
- Padding ignored during optimization

---

## 🔍 Decoding

- Greedy Search
- Beam Search (best performance)

---

## 🛠️ Tech Stack

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- CUDA

---

## 📁 Repository Structure

```
.
├── notebooks/
├── src/
├── data/
├── checkpoints/
├── results/
└── README.md
```

---

## 📈 Key Findings

- Transformers outperform recurrent architectures.
- Subword tokenization significantly improves performance.
- Multilingual training improves cross-lingual transfer.
- Beam search produces superior translations.

---

## 👨‍💻 Author

**Shreyansh Dewangan**  
Indian Institute of Technology Kanpur

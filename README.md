# Clickbait Detection and Rhetorical Strategy Analysis using NLP

## Overview

This project explores **clickbait detection** as a computational case study of persuasive headline analysis.

The objective is not only to classify headlines as clickbait or non-clickbait, but also to compare different Natural Language Processing (NLP) approaches and analyze the linguistic patterns associated with clickbait style.

The project includes:

- classical machine learning with **TF-IDF + Logistic Regression**
- dense semantic representations with **averaged GloVe embeddings**
- sequence modeling with **LSTM**
- a more advanced **BiLSTM + Attention** architecture
- **error analysis** and **rhetorical pattern interpretation**

---

## Research Question

Can we automatically detect clickbait headlines using different text representation techniques and machine learning models?

More specifically:

- How does TF-IDF perform compared to dense word embeddings?
- Do sequence-based neural models outperform classical methods?
- Which linguistic patterns are associated with clickbait headlines?
- What kinds of errors do the models make?

---

## Dataset

This project uses the `christinacdl/clickbait_detection_dataset` dataset, which contains English headlines labeled as:

- **0 = non-clickbait**
- **1 = clickbait**

In this project, clickbait is treated as a specific form of **attention-oriented persuasive headline writing**.

---

## Models Compared

The following approaches were implemented and evaluated:

1. **TF-IDF + Logistic Regression**
2. **Averaged GloVe Embeddings + Logistic Regression**
3. **LSTM**
4. **BiLSTM + Attention**

---

## Final Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| BiLSTM + Attention | 0.9554 | 0.9553 |
| LSTM | 0.9528 | 0.9527 |
| TF-IDF + Logistic Regression | 0.9200 | 0.9200 |
| Averaged GloVe + Logistic Regression | 0.9180 | 0.9180 |

---

## Main Findings

- Classical lexical features already provide a strong baseline.
- Averaged static embeddings are competitive, but slightly below TF-IDF.
- The main performance improvement comes from **sequence-aware neural models**.
- **BiLSTM + Attention** achieves the best overall results, although the improvement over standard LSTM is moderate.
- Error analysis shows that some clickbait headlines remain difficult to classify because they are rhetorically subtler than typical clickbait patterns.

---

## Project Structure

```text
clickbait-detection-nlp/
├── README.md
├── clickbait_detection_analysis.ipynb
├── requirements.txt
└── .gitignore

# Legal Clause Similarity (NLP) — CS-452 Assignment 02

**NUCES FAST, Islamabad**
**Department of Computer Science**
**Course:** Deep Learning (CS-452)
**Assignment:** 02 — Legal Clause Similarity (NLP)
**Due Date:** 10 November 2025

**Student:** `Irtaza Jawad`
**FAST ID:** `21i-1376`

---

## 1. Introduction

Legal clause similarity determines whether two legal clauses convey the same or similar meaning, even with different phrasing. This is useful in **contract review**, **document comparison**, and **legal text retrieval**.

In this assignment, two **non-transformer Siamese models** were implemented and compared:

* **Siamese BiLSTM**
* **Siamese Attention-based encoder**

The workflow includes **pairwise dataset construction**, **model training**, and **performance evaluation**.

---

## 2. Dataset

* **Source:** [Legal Clause Dataset (Kaggle)](https://www.kaggle.com/datasets/bahushruth/legalclausedataset?select=acceleration.csv) — 395 clause categories
* **Total Clauses:** 150,881
* **Clause Types:** 395

**Pair Construction:**

| Label     | Description                     | Count  |
| --------- | ------------------------------- | ------ |
| 1         | Similar (same category)         | 12,244 |
| 0         | Dissimilar (different category) | 12,244 |
| **Total** |                                 | 24,488 |

**Preprocessing:**

* Tokenizer: vocab size = 20,000
* Max sequence length = 300
* Labels: 0 = dissimilar, 1 = similar

---

## 3. Data Splits

| Split      | Count  | %   |
| ---------- | ------ | --- |
| Train      | 17,141 | 70% |
| Validation | 3,673  | 15% |
| Test       | 3,674  | 15% |

Minor clause overlaps exist, which is acceptable.

---

## 4. Model Architectures

### **Model 1: Siamese BiLSTM**

* Embedding (128) → BiLSTM → Dense(128 ReLU)
* Similarity: abs-diff + element-wise multiply
* Output: Dense(1, Sigmoid)
* **Params:** ~3.29M

### **Model 2: Siamese Attention Encoder**

* Embedding (128) → BiLSTM → Custom Attention → Dense(128)
* Similarity: abs-diff + element-wise multiply
* **Params:** ~2.91M

---

## 5. Training Configuration

* Optimizer: Adam (lr=0.001)
* Loss: Binary Cross-Entropy
* Batch size: 64
* Max epochs: 30
* Early stopping and learning rate reduction used

**Convergence:**

| Model     | Epochs |
| --------- | ------ |
| BiLSTM    | 13     |
| Attention | 9      |

---

## 6. Results (Test Set)

| Metric    | BiLSTM     | Attention  |
| --------- | ---------- | ---------- |
| Accuracy  | **0.9845** | 0.9834     |
| Precision | 0.9858     | **0.9994** |
| Recall    | **0.9831** | 0.9673     |
| F1-Score  | **0.9845** | 0.9831     |
| ROC-AUC   | **0.9989** | 0.9861     |
| PR-AUC    | **0.9990** | 0.9906     |

**Observations:**

* BiLSTM is slightly better balanced with high recall
* Attention has very high precision but lower recall

---

## 7. Discussion

* **BiLSTM:** Best overall performance and generalization
* **Attention:** Preferred when **avoiding false positives**

Both models outperform random (~50%) and confirm meaningful semantic learning.

---

## 8. Strengths & Weaknesses

| Model         | Strengths                       | Weaknesses                              |
| ------------- | ------------------------------- | --------------------------------------- |
| **BiLSTM**    | Best overall accuracy & F1      | Slightly more false positives           |
| **Attention** | Highest precision; fewer epochs | Lower recall; slightly lower ROC/PR-AUC |

---

## 9. Conclusions

* Both models achieve **>98% accuracy**
* BiLSTM is the strongest baseline overall
* Attention model is preferred for **high-precision scenarios**
* Validation checks confirm **no leakage** and meaningful learning

---

## 10. Future Work

* Hard negative mining between semantically similar clause types
* Clause-type-held-out evaluation for stricter generalization
* Explore CNN/GRU models and subword tokenization
* Measure wall-clock training times across models

---

## 11. Figures (To Include in Final Report)

* Training loss & accuracy curves
* Confusion matrices
* ROC curves (both models)
* Precision–Recall curves
* Metric comparison bar charts and tables

---

### End of Report

---


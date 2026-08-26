# ELA-1: Phishing & Malicious Email Classifier


## Submission Details

| Field | Details |
|-------|---------|
| **Name** | Pulluri Pranavi |
| **Roll Number** | 23071A67B9 |
| **Department** | CSE-DS, CyS and AI&DS |
| **Assignment** | ELA-1 — Deep Learning Applications |
| **Track** | Track 1: Phishing & Malicious Email Classifier (Security Focus) |

---

## 📓 Colab Notebook (Source Code)

> 🔗 **[Click here to open the Google Colab Notebook](https://drive.google.com/file/d/1CmOpUQldmJi92PZqC_IXlXFiz6btzCN2/view?usp=drive_link)**


---

## 📋 Problem Statement

**DEPARTMENT OF CSE-DS, CyS AND AI&DS — DEEP LEARNING APPLICATIONS — ELA-1**

You are tasked with building a Deep Learning-based pipeline that integrates with textual email data
(simulating a Gmail inbox environment). Your system must accept raw email text payloads and accurately
classify them into distinct operational categories to automate inbox management.

**Track 1 chosen:** Phishing & Malicious Email Classifier (Security Focus)

---

## 📊 Dataset

**SMS Spam Collection Dataset** (UCI Machine Learning Repository)  
Adapted to simulate email inbox payloads with phishing-style subject lines.

| Split | Samples | Legitimate | Phishing |
|-------|---------|-----------|---------|
| Train | 3,900   | 3,377     | 523     |
| Val   | 836     | 724       | 112     |
| Test  | 836     | 724       | 112     |

> **Auto-downloaded in notebook** via HuggingFace `datasets` library — no manual download needed.  

---

## 🧠 Models Implemented

### 1. Bidirectional LSTM (Baseline — Sequential Model)
- Embedding → SpatialDropout → BiLSTM×2 → Dense → Sigmoid
- Optimizer: Adam (lr=1e-3), EarlyStopping, ReduceLROnPlateau

### 2. DistilBERT Fine-tuned (Pre-trained Transformer)
- `distilbert-base-uncased` from HuggingFace
- Optimizer: AdamW (lr=2e-5), Linear Warmup Scheduler
- Trained on Google Colab T4 GPU

---

## 📈 Results

| Model | Accuracy | Macro F1 | Phishing F1 |
|-------|----------|----------|-------------|
| Bidirectional LSTM | 97.1% | 94.2% | 88.9% |
| DistilBERT (Fine-tuned) | **99.1%** | **98.1%** | **96.9%** |

---
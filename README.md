````markdown
# DEPARTMENT OF CSE-CyS, DS and AI&DS
# DEEP LEARNING APPLICATIONS - ELA-1

---

## 1. PROBLEM STATEMENT

You are tasked with building a Deep Learning-based pipeline that integrates with textual email data (simulating a Gmail inbox environment). Your system must accept raw email text payloads and accurately classify them into distinct operational categories to automate inbox management.

### Selected Implementation

**Track 1: Phishing & Malicious Email Classifier (Security Focus)**

The implemented system classifies raw email messages into:

- **Safe / Legitimate**
- **Phishing / Malicious**

---

## 2. TECHNICAL REQUIREMENTS & CONSTRAINTS

### Dataset

A synthetic dataset containing **2,000 labeled emails** was created for this project.

| Category | Number of Emails |
|---|---:|
| Safe / Legitimate | 1,000 |
| Phishing / Malicious | 1,000 |
| **Total** | **2,000** |

The dataset contains:

- `email` — raw email text
- `label` — classification label

Label mapping:

```text
0 → Safe / Legitimate
1 → Phishing / Malicious
````

### Framework

* **Python 3.x**
* **TensorFlow / Keras**

### Baseline Architecture

A sequential **LSTM** model is implemented.

```text
Raw Email
    ↓
Text Cleaning
    ↓
Tokenization
    ↓
Padding / Truncation
    ↓
Embedding
    ↓
LSTM
    ↓
Dropout
    ↓
Dense
    ↓
Sigmoid
    ↓
Safe / Phishing
```

### Preprocessing

The email text is processed using:

* Lowercase conversion
* HTML tag removal when present
* Whitespace normalization
* Tokenization
* Padding / truncation

Configuration:

* Vocabulary size: **5,000**
* Maximum sequence length: **100**

### Model Configuration

| Layer     | Configuration   |
| --------- | --------------- |
| Embedding | 64 dimensions   |
| LSTM      | 64 units        |
| Dropout   | 0.5             |
| Dense     | 32 units, ReLU  |
| Output    | 1 unit, Sigmoid |

### Training Configuration

| Parameter        | Value                |
| ---------------- | -------------------- |
| Optimizer        | Adam                 |
| Loss Function    | Binary Cross-Entropy |
| Batch Size       | 32                   |
| Maximum Epochs   | 15                   |
| Validation Split | 20%                  |

---

## 3. DELIVERABLES

### Source Code

The complete Google Colab notebook contains:

* Dataset loading
* Dataset checking
* Text preprocessing
* Tokenization
* Padding / truncation
* Train-test split
* LSTM model implementation
* Model training
* Accuracy and loss curves
* Test-set evaluation
* Confusion Matrix
* F1 Score
* New email prediction

### Google Colab Notebook

**Public Google Colab Link:**

[Open Google Colab Notebook](https://colab.research.google.com/drive/1DjyReGrXQ3gzsi159V37gEFCJ-mDnGrI?usp=sharing)

### Project Report

A concise **3-page PDF project report** is included in this repository.

The report contains:

* **Abstract & Data Preprocessing Workflow**

  * Text cleaning
  * Tokenization
  * Padding / truncation

* **Model Architecture Diagram & Hyperparameters**

  * LSTM architecture
  * Model configuration
  * Training parameters

* **Evaluation Metrics**

  * Accuracy curve
  * Loss curve
  * Confusion Matrix
  * F1 Score

---

# PROJECT IMPLEMENTATION

## 4. DATASET

The project uses a synthetic dataset of 2,000 labeled email messages.

```text
Total Emails       : 2,000
Safe Emails        : 1,000
Phishing Emails    : 1,000
Training Samples   : 1,600
Testing Samples    : 400
```

The dataset is available in:

`phishing_email_dataset.csv`

---

## 5. DATA PREPROCESSING WORKFLOW

The preprocessing pipeline is:

```text
Raw Email
    ↓
Text Cleaning
    ↓
Tokenization
    ↓
Padding / Truncation
```

### Text Cleaning

The following operations are performed:

* Convert text to lowercase
* Remove HTML tags when present
* Remove unnecessary extra whitespace

### Tokenization

The Keras tokenizer converts email text into numerical sequences.

A vocabulary size of **5,000** is used.

### Padding / Truncation

All email sequences are converted to a fixed length of **100 tokens**.

---

## 6. TRAINING AND TESTING

The dataset is divided into:

```text
80% → Training
20% → Testing
```

Therefore:

```text
Training → 1,600 emails
Testing  → 400 emails
```

The test dataset is kept separate and is used only for final evaluation.

---

## 7. MODEL ARCHITECTURE

The project uses the following Sequential LSTM architecture:

```text
Embedding Layer
      ↓
LSTM Layer
      ↓
Dropout Layer
      ↓
Dense Layer
      ↓
Sigmoid Output
```

### Architecture Details

```text
Embedding  → 64 dimensions
LSTM       → 64 units
Dropout    → 0.5
Dense      → 32 units, ReLU
Output     → 1 unit, Sigmoid
```

The output probability is converted into the final classification:

```text
Probability < 0.5  → Safe
Probability ≥ 0.5  → Phishing
```

---

## 8. EVALUATION

The final model is evaluated on the unseen test dataset using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

### Final Results

| Metric        |   Result |
| ------------- | -------: |
| Test Accuracy | **100%** |
| Precision     | **100%** |
| Recall        | **100%** |
| F1 Score      | **100%** |

### Confusion Matrix

The test dataset contains:

```text
200 Safe emails
200 Phishing emails
```

The recorded confusion matrix is:

```text
                    Predicted
                  Safe   Phishing

Actual Safe        200       0

Actual Phishing      0     200
```

---

## 9. NEW EMAIL PREDICTION

The trained LSTM model accepts a new raw email and returns:

* Phishing probability
* Safe / Phishing classification

Example workflow:

```text
Raw Email
   ↓
Cleaning
   ↓
Tokenization
   ↓
Padding
   ↓
Trained LSTM
   ↓
Prediction
```

The notebook demonstrates predictions using:

* A legitimate email
* A phishing-style email

---

## 10. PROJECT FILES

```text
ELA-1/
│
├── README.md
├── DLA_assignment.ipynb
├── phishing_email_dataset.csv
└── DLA_ELA1_Phishing_Email_Classifier_Report.pdf
```

### File Description

| File                                            | Description                           |
| ----------------------------------------------- | ------------------------------------- |
| `README.md`                                     | Project documentation                 |
| `DLA_assignment.ipynb`                          | Complete Deep Learning implementation |
| `phishing_email_dataset.csv`                    | Synthetic labeled email dataset       |
| `DLA_ELA1_Phishing_Email_Classifier_Report.pdf` | Required 3-page PDF report            |

---

## 11. ASSIGNMENT REQUIREMENTS CHECKLIST

* [x] Track 1 — Phishing & Malicious Email Classifier
* [x] Raw textual email input
* [x] At least 1,500 labeled emails
* [x] Synthetic dataset of 2,000 emails
* [x] Python 3.x
* [x] TensorFlow / Keras
* [x] Sequential LSTM model
* [x] Text cleaning
* [x] Tokenization
* [x] Padding / truncation
* [x] Model architecture
* [x] Hyperparameter configuration
* [x] Model training
* [x] Accuracy curve
* [x] Loss curve
* [x] Confusion Matrix
* [x] F1 Score
* [x] New email prediction
* [x] Public Google Colab notebook
* [x] 3-page PDF project report

---

## 12. LIMITATION

The dataset used for this project is synthetic and was created for academic demonstration.

Therefore, the 100% test performance should not be interpreted as production-level phishing detection performance.

A real-world phishing detection system would require a larger and more diverse collection of real labeled emails and additional validation on unseen real-world data.

---

## 13. CONCLUSION

This project implements a complete Deep Learning pipeline for phishing and malicious email classification.

The system accepts raw email text, performs text preprocessing, converts the text into numerical sequences, and uses an LSTM-based sequential model to classify emails as Safe or Phishing.

The final evaluation on the synthetic hold-out test dataset achieved:

* **100% Test Accuracy**
* **100% Precision**
* **100% Recall**
* **100% F1 Score**

The implementation covers the required components of the **Deep Learning Applications ELA-1 assignment**.

```
```

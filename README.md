# ELA-1 — PyTorch Phishing & Malicious Email Classifier

## Track
Track 1: Phishing & Malicious Email Classifier

## Model
PyTorch Bidirectional LSTM (BiLSTM)

## Dataset
3,000 deterministic synthetic labelled emails, satisfying the assignment requirement of at least 1,500 labelled emails.

- Legitimate: 1,500
- Phishing: 1,500
- Train: 2,100
- Validation: 450
- Test: 450

## Results from the fixed-seed run

| Metric | Score |
|---|---:|
| Accuracy | 100.00% |
| Precision | 100.00% |
| Recall | 100.00% |
| F1-score | 100.00% |

Confusion matrix:

```text
                 Predicted
              Legit  Phish
Actual Legit    225     0
       Phish      0   225
```

## Files

- `ELA_1_PyTorch_Phishing_Email_Classifier.ipynb` — Colab-ready source notebook
- `Project_Report.pdf` — concise 3-page report
- `assets/` — architecture and evaluation figures

## Colab

https://colab.research.google.com/drive/1ZGjZBXiK4I0rWSvL8pdKjyrWLz1d5eaY?usp=sharing

## Submission

Submission - M.Vashist Reddy - 23071A67A8


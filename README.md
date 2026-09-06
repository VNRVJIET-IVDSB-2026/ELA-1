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

Upload the notebook to Google Colab and enable GPU if available. The notebook automatically selects CUDA when available and otherwise runs on CPU.

## Submission

Push the notebook and PDF to your personal fork of the official ELA-1 repository and open a PR using:

`Submission - [Your Name] - [Your Roll Number]`

## Note on results

The dataset is synthetic, which is permitted by the assignment. The perfect score is specific to this controlled synthetic corpus and should not be presented as evidence of production-grade phishing detection.

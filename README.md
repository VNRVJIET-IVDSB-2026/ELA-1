# Track 1 — Phishing & Malicious Email Classifier (Deep Learning ELA-1)

Dept. of CSE-CyS, DS and AI&DS · Security-Focus track.

**Name:** Pettem Akhilvarsh &nbsp;·&nbsp; **Roll No:** 24075A6710

## Colab notebook (public link)
https://colab.research.google.com/drive/1vwl-DE2lOGyzlA07TPlE0clTaTdQGz4I?usp=sharing

## Files
| File | Purpose |
|------|---------|
| `Phishing_Email_Classifier.ipynb` | **Main deliverable** — upload to Google Colab and run. Self-contained (generates its own 1,600-email dataset, no Kaggle needed). |
| `24075A6710 ELA Report.pdf` | 3-page project report. 

## How to run in Google Colab
1. Go to https://colab.research.google.com → **File ▸ Upload notebook** → choose `Phishing_Email_Classifier.ipynb`.
2. (Recommended) **Runtime ▸ Change runtime type ▸ T4 GPU**.
3. **Runtime ▸ Run all**. Training takes ~1–2 min. The notebook prints the accuracy/F1, shows the
   loss/accuracy curves, confusion matrix and ROC curve, and runs a live inference demo.
4. To share: **File ▸ Share ▸ Anyone with the link (Viewer)** and copy the public link into your submission.

## Model
Bidirectional LSTM (sequential model) in TensorFlow/Keras:
`Embedding(64) → BiLSTM(64) → GlobalMaxPool1D → Dropout(0.5) → Dense(32,relu) → Dropout(0.3) → Dense(1,sigmoid)`.
Adam optimiser, binary cross-entropy, EarlyStopping (patience 3). Test F1 ≈ 0.99 on the seeded synthetic set.

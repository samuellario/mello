# Machine learning

Everything related to **training and evaluating** the urgency and category classifiers. Inference is served by [`services/classifier`](../services/classifier).

Keeping training separate from serving is common practice: experiments can change freely without touching the production service, which only receives a versioned model file.

## Layout

```
ml/
├── data/
│   ├── raw/          Original datasets (not committed, see below)
│   └── processed/    Cleaned, labeled and split data
├── notebooks/        Exploratory data analysis and experiments
├── src/              Reproducible pipeline: preprocess.py, train.py, evaluate.py
└── reports/          Metrics, confusion matrices and model cards
```

## Pipeline

1. **Data:** public support-ticket datasets, translated/adapted to Spanish, or a documented synthetic dataset.
2. **Split:** stratified 70 / 15 / 15 (train / validation / test). The test set is only used once, for the final evaluation.
3. **Model:** `TfidfVectorizer` (unigrams + bigrams) + `LogisticRegression` with balanced class weights. One model for urgency, one for category.
4. **Baseline:** keyword rules, to prove the model adds real value.
5. **Metrics:** accuracy, precision, recall, F1 per class and confusion matrix. Target: **accuracy ≥ 75 %**.
6. **Export:** versioned `*.joblib` artifacts copied to `services/classifier/models`.

## Data sources

*To be documented: name, link, license, language and size of each dataset.*

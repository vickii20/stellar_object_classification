# Stellar Object Classification

Classify astronomical objects into **Galaxy**, **Star**, or **Quasar (QSO)** from SDSS photometric and spectroscopic data.

**🔗 [Live Demo](https://vickiii.netlify.app/projects/stellar-prediction)** · **📖 [XGBoost Article](https://www.linkedin.com/pulse/gradient-boosting-vs-extreme-xgboost-vignesh-r-vokkc/)** · **🧠 [AdaBoost Article](https://www.linkedin.com/pulse/adaptive-boosting-algorithm-vignesh-r-yd5gc/)**

## Overview

- **Dataset:** [SDSS17 Stellar Classification](https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17) — 100,000 objects, 17 features, 3 classes (Galaxy, Star, QSO).
- **Model:** Soft-voting ensemble of **XGBoost + AdaBoost**, tuned with `RandomizedSearchCV` (5-fold stratified CV).
- **Accuracy:** **97.85%** on held-out test data (train 99.97%).
- **Artifact:** Serialized `stellar_model.pkl` (model + label encoder) using `joblib`.

## Model Pipeline

1. **EDA & Preprocessing** — no missing values; `LabelEncoder` on target; no scaling needed for tree-based models.
2. **Training** — 80/20 stratified train-test split.
3. **Tuning** — randomized search over hyperparameters and ensemble weights.
4. **Evaluation** — classification report and confusion matrix.
5. **Export** — final ensemble retrained on 100% data and saved as `stellar_model.pkl`.

## Results

| Class | Precision | Recall | F1-score |
|---|---|---|---|
| GALAXY | 0.98 | 0.99 | 0.98 |
| QSO | 0.96 | 0.93 | 0.95 |
| STAR | 0.99 | 1.00 | 1.00 |
| **Accuracy** | | | **0.98** |

## Project Structure

```
├── Model Scripts/
│   └── Model_development.ipynb   # EDA, training, tuning, evaluation, export
├── Sources/
│   └── star_classification.csv   # SDSS17 dataset
└── README.md
```

## Run Locally

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost scipy joblib
jupyter notebook "Model Scripts/Model_development.ipynb"
```

## Links

- [Live Demo](https://vickiii.netlify.app/projects/stellar-prediction)
- [XGBoost Article](https://www.linkedin.com/pulse/gradient-boosting-vs-extreme-xgboost-vignesh-r-vokkc/)
- [AdaBoost Article](https://www.linkedin.com/pulse/adaptive-boosting-algorithm-vignesh-r-yd5gc/)
- [Portfolio](https://vickiii.netlify.app)

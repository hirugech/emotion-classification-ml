# Emotion Classification from Heart-Rate Variability (POPANE Study 4)

Classifying emotional states from heart-rate-variability (HRV) features with classical machine learning.
Work carried out during my curricular internship at the **University of Messina** (Oct 2024 – Jan 2025), supervised by Prof. Armando Ruggeri.

**Best result:** Logistic Regression, **70.6% accuracy** and **68.2% weighted F1** on a held-out test set (3 classes).

## Problem

Can physiological signals tell us what someone is feeling? Using HRV features from **83 participants** in Study 4 of the POPANE dataset, the goal is to classify three experimental conditions:

| Label | Condition | Samples |
| --- | --- | --- |
| -1 | Baseline | 83 |
| 210 | Fear | 43 |
| 110 | Neutral | 40 |

Dataset: 166 rows, 19 HRV features (time-domain, frequency-domain and non-linear measures such as `HRV_SDNN`, `HRV_LF`, `HRV_DFA_alpha1`).

## Pipeline

1. **Data quality checks:** missing values, duplicates, data types, distributions
2. **Outlier handling:** detected with the IQR rule and Z-scores (|z| > 2.5), replaced with the feature median
3. **EDA:** histograms, pair plots, correlation heatmap
4. **Scaling:** standardisation with `StandardScaler`
5. **Feature selection:** three methods compared (ANOVA F-test, Recursive Feature Elimination and Random Forest importance); 6 features were selected by all three, and the 7 Random Forest-selected features were used for modelling
6. **Modelling:** Logistic Regression, linear SVM and Random Forest, on an 80/20 train/test split (132 train / 34 test, `random_state=42`)
7. **Evaluation:** accuracy, weighted precision / recall / F1, classification report and confusion matrices

## Results

| Model | Accuracy | Precision | Recall | F1 |
| --- | --- | --- | --- | --- |
| **Logistic Regression** | **70.59%** | **69.74%** | **70.59%** | **68.18%** |
| SVM (linear) | 64.71% | 53.51% | 64.71% | 56.39% |
| Random Forest | 52.94% | 54.58% | 52.94% | 53.47% |

<p align="center">
  <img src="images/confusion_matrix_logistic_regression.png" alt="Confusion matrix, Logistic Regression" width="380">
</p>

**Findings**
- The baseline condition is recognised most reliably by all models.
- Fear and neutral are harder to separate: they have fewer samples and overlapping HRV distributions.
- `HRV_SDNN`, `HRV_Prc20NN`, `HRV_SD2` and the DFA features were among the most informative.

<p align="center">
  <img src="images/anova_feature_scores.png" alt="ANOVA F-test feature scores" width="560">
</p>

## Limitations and next steps

- The dataset is small (166 samples, 34 in the test set), so results vary with the split. A stratified split with repeated cross-validation would give a more stable estimate.
- Scaling and feature selection were fitted on the full dataset before splitting. Fitting them inside a scikit-learn `Pipeline` on training data only would avoid optimistic bias.
- Class imbalance could be addressed with class weights or resampling, and gradient-boosting models could be tried.

## Repository structure

```
emotion-classification-ml/
├── data/          # dataset is not included (see data/README.md)
├── images/        # figures exported from the notebook
├── notebooks/
│   └── emotion_classification_popane.ipynb
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/hirugech/emotion-classification-ml.git
cd emotion-classification-ml
pip install -r requirements.txt
# place Dataset_Study4.csv in data/ (see data/README.md)
jupyter notebook notebooks/emotion_classification_popane.ipynb
```

## Data

The data comes from the public **POPANE** database (Psychophysiology of Positive and Negative Emotions):
Behnke, M., Buchwald, M., Bykowski, A., Kupiński, S., & Kaczmarek, L. D. (2022). *Psychophysiology of positive and negative emotions, dataset of 1157 cases and 8 biosignals.* Scientific Data, 9, 10. [doi:10.1038/s41597-021-01117-0](https://doi.org/10.1038/s41597-021-01117-0) · [OSF repository](https://osf.io/94bpx/)

The data file is not redistributed here.

## Author

**Hirut Getachew Regassa**, MSc Data Science student, University of Messina
[LinkedIn](https://www.linkedin.com/in/hirut-getachew)

# Emotion Classification from Heart Rate Variability

This project was developed during my curricular internship at the University of Messina (October 2024 to January 2025), under the supervision of Prof. Armando Ruggeri.

The objective was to investigate whether heart rate variability (HRV) features could be used to distinguish between baseline, fear and neutral experimental conditions using machine learning.

## Dataset

The data comes from Study 4 of the POPANE database (Psychophysiology of Positive and Negative Emotions).

The dataset used in this project contains 166 observations and 19 HRV features.

| Condition | Observations |
|---|---:|
| Baseline | 83 |
| Fear | 43 |
| Neutral | 40 |

## Methodology

- Checked for missing values, duplicates and abnormal feature values.
- Compared IQR and Z-score methods for detecting outliers. Values identified by the IQR method were replaced with the corresponding feature median.
- Examined feature distributions and correlations.
- Standardised the numerical features using StandardScaler.
- Compared three feature selection methods: ANOVA F-test, Recursive Feature Elimination and Random Forest.
- Used seven features selected by Random Forest to train and evaluate three classification models.

The original analysis used an 80/20 train-test split, with 132 training observations and 34 test observations.

## Original internship results

| Model | Accuracy | Weighted precision | Weighted recall | Weighted F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 70.59% | 69.74% | 70.59% | 68.18% |
| Linear SVM | 64.71% | 53.51% | 64.71% | 56.39% |
| Random Forest | 52.94% | 54.58% | 52.94% | 53.47% |

Logistic Regression achieved the highest accuracy and weighted F1 score among the three models.

The baseline condition was easier to classify than fear and neutral. Logistic Regression correctly classified 17 of the 19 baseline observations in the test set, compared with two of seven neutral observations.

![Logistic Regression confusion matrix](images/confusion_matrix_logistic_regression.png)

## Limitations

The dataset is relatively small, and the original evaluation is based on a single train-test split.

Outlier treatment, standardisation and feature selection were performed before splitting the dataset. This may have introduced data leakage and affected the reported performance.

## Follow-up evaluation (January 2027)

The [follow-up notebook](notebooks/popane_followup_evaluation.ipynb) revisits the original analysis using preprocessing and feature selection fitted only on training data. It retains the original results for comparison and adds a majority-class baseline.

| Model | Original accuracy | Revised row-level accuracy |
|---|---:|---:|
| Logistic Regression | 70.59% | 52.94% |
| Linear SVM | 64.71% | 58.82% |
| Random Forest | 52.94% | 41.18% |
| Majority baseline | — | 55.88% |

The follow-up also tests five-fold cross-validation with inferred adjacent baseline/experimental pairs. Mean accuracy ranged from 44.52% to 48.27%, below the 50% majority baseline. The CSV has no participant identifiers, so the pairing is unverified and these results are exploratory rather than a confirmed participant-independent evaluation.

## How to run

Clone the repository and install the dependencies listed in `requirements.txt`.

Download the dataset following the instructions in [data/README.md](data/README.md), then open the [original internship notebook](notebooks/emotion_classification_popane.ipynb) or the [follow-up evaluation notebook](notebooks/popane_followup_evaluation.ipynb) in Jupyter Notebook and run the cells in order.

## Reference

Behnke, M., Buchwald, M., Bykowski, A., Kupiński, S., & Kaczmarek, L. D. (2022). Psychophysiology of positive and negative emotions, dataset of 1157 cases and 8 biosignals. Scientific Data, 9, 10.

[Research paper](https://doi.org/10.1038/s41597-021-01117-0) | [POPANE dataset](https://osf.io/94bpx/)

## Author

Hirut Getachew Regassa

MSc Data Science, University of Messina

[LinkedIn](https://www.linkedin.com/in/hirut-getachew)

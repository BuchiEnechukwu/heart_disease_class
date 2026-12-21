
# Heart Disease Prediction & Risk Factor Analysis

## Overview

This project uses the 303-row UCI Cleveland Heart Disease dataset (accessed via Kaggle) to answer two questions:

1. Can we accurately classify whether a patient has heart disease using clinical, demographic, and stress-test features?
2. Which clinical features show the strongest predictive associations with heart disease in the model?

## Data Source & Preprocessing

- **Source:** [UCI Machine Learning Repository – Heart Disease (Cleveland Database)](https://archive.ics.uci.edu/dataset/45/heart+disease), accessed via Kaggle's 303-row `heart.csv` mirror.
- **Target Label Verification:** In the original UCI Cleveland dataset, `0` denotes no disease (~54% of records) and `1–4` denote heart disease (~46% of records). In the Kaggle CSV mirror, these labels are reversed (`1` = 165 rows, `0` = 138 rows). Cross-checking class distributions and clinical markers (`ca`, `oldpeak`, `exang`) supported the identification of the inversion, so the target was recoded (`Y = 1 - df['target']`) to restore `1 = heart disease` and `0 = no disease`.
- **Encoding Artifacts:** The Kaggle CSV encodes `thal` as `1–3` (rather than `3, 6, 7`) and converts seven missing entries (`?`) from the original UCI file into `ca = 4` (5 rows) and `thal = 0` (2 rows). These seven records were excluded from the analysis.
- **Feature Pipeline:** Numeric features were standardised using `StandardScaler`, while nominal categorical variables (`cp`, `restecg`, `slope`, `thal`) were one-hot encoded using `OneHotEncoder(drop='first')` inside a `scikit-learn` `Pipeline` to prevent data leakage.

## Model Comparison

Models were evaluated using 5-fold cross-validation (`ROC-AUC`) on the training set and tested on a held-out 20% split (`random_state=30`).

A probability threshold of `0.35` was applied to prioritise heart disease recall over the default `0.50` cutoff.

| Model | 5-Fold CV ROC-AUC | Test ROC-AUC | Heart Disease Recall | Heart Disease F1 |
| :--- | :--- | :--- | :--- | :--- |
| **Logistic Regression (OHE)** | **0.917** | **0.874** | **0.76** (`16/21`) | **0.76** |
| **Random Forest** | 0.904 | 0.804 | 0.71 (`15/21`) | 0.64 |
| **XGBoost** | 0.889 | 0.729 | 0.71 (`15/21`) | 0.65 |

## Key Findings

### 1. Model Selection

Regularised Logistic Regression with one-hot encoding performed best on this dataset:

- **Cross-validation ROC-AUC:** 0.917
- **Test ROC-AUC:** 0.874
- **Overall accuracy:** 83%
- **Heart disease recall:** 0.76
- **Heart disease F1-score:** 0.76

Lowering the classification threshold from `0.50` to `0.35` increased heart disease recall from `0.62` (`13/21`) to `0.76` (`16/21`).

### 2. Positive Predictive Associations

The following features showed positive associations with predicted heart disease in the regularised Logistic Regression model (`OR > 1`):

| Feature | Odds Ratio |
| :--- | ---: |
| Number of coloured vessels (`ca`) | 2.85 |
| Reversible thalassemia defect (`thal_3`) | 1.89 |
| Male sex (`sex`) | 1.88 |
| Exercise-induced ST depression (`oldpeak`) | 1.76 |
| Exercise-induced angina (`exang`) | 1.56 |

### 3. Negative Predictive Associations

The following features showed negative associations with predicted heart disease (`OR < 1`):

| Feature | Odds Ratio |
| :--- | ---: |
| Chest pain category (`cp_3`) | 0.22 |
| Chest pain category (`cp_2`) | 0.27 |
| ST slope category (`slope_2`) | 0.46 |
| Thalassemia category (`thal_2`) | 0.55 |
| Maximum heart rate achieved (`thalach`) | 0.69 |

### 4. Low Independent Predictive Signal

The following features showed relatively limited predictive associations after accounting for other variables in the Logistic Regression model:

- Resting cholesterol (`chol`)
- Fasting blood sugar (`fbs`)
- Resting ECG category (`restecg_2`)

Their odds ratios were approximately 1, suggesting limited independent signal within the fitted model.

## Limitations

This analysis uses a relatively small dataset of 303 patient records, with seven records excluded due to missing-value encoding artifacts. This may limit the generalisability of the findings.

Model performance was assessed using cross-validation and a held-out test set, but external validation on an independent clinical dataset was not conducted.

The `0.35` probability threshold should be tuned through cross-validation on larger cohorts before clinical application.

The identified predictors represent statistical associations within the Logistic Regression model rather than established causal risk factors.

## Tools Used

- **Programming:** Python
- **Data Processing:** pandas, NumPy
- **Visualisation:** Matplotlib
- **Machine Learning:** scikit-learn, XGBoost
- **Techniques:** Data preprocessing, feature encoding, Logistic Regression, Random Forest, XGBoost, cross-validation, ROC-AUC evaluation, odds-ratio interpretation

## Disclaimer

This project is intended for educational and research purposes only. The models have not been clinically validated and should not be used for medical diagnosis or treatment decisions.

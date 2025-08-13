# Heart Disease Risk Prediction (Framingham) — Course Project

This repository contains a **Human-Centered AI** course project that builds and evaluates classic ML models to predict **10-year risk of coronary heart disease (CHD)** using the Framingham heart study dataset.

> **Why no resampling?**  
> The dataset is **imbalanced** (far fewer positives than negatives). We **intentionally did not use any resampling (e.g., SMOTE/undersampling/oversampling)** because this is a **course project in Human-Centered AI** and we wanted to:
> - keep the **class distribution close to the real world**, so students can see how metrics behave under imbalance,  
> - highlight **trade-offs** (e.g., precision vs. recall, threshold effects), and  
> - encourage **transparent reporting** instead of hiding imbalance with synthetic data.  
>
> **Future work.** We plan to **collect and include more samples from real people** to move toward a **more balanced dataset**, then compare native data growth vs. algorithmic resampling. We’ll also explore **threshold tuning, calibration, cost-sensitive learning,** and **fairness** analyses.

---

## Contents

- Exploratory data analysis (EDA)
- Baseline and engineered feature sets
- Preprocessing pipeline (scaling)
- Multiple models (Logistic Regression, SVM, k-NN, Decision Tree, Random Forest)
- Evaluation with accuracy, precision, recall, F1, ROC-AUC and confusion matrices
- Visual comparisons of models

---

## Dataset

- Input file: `framingham.csv` (standard Framingham heart study tabular data)  
- Target column: **`TenYearCHD`** (0/1)

> ⚠️ Missing values are **dropped** in this project (`data = data.dropna()`), for simplicity and transparency in a teaching setting.

---

## Feature Engineering (formulas & explanations)

In addition to the original variables, we create the following engineered features:

| Feature name            | Formula / Rule                                                                 | Rationale (short)                                           |
|-------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------|
| `bp_age_ratio`          | `sysBP / age`                                                                   | Systolic BP relative to age                                  |
| `heart_stress_index`    | `heartRate / (1 + diaBP)`                                                       | Proxy for cardiovascular “stress”                            |
| `chol_age_ratio`        | `totChol / age`                                                                 | Cholesterol relative to age                                  |
| `young_risk`            | `1 if (age<45 & totChol>250 & heartRate>85) else 0`                             | Flags high-risk pattern in young subjects                    |
| `heart_recovery_ratio`  | `heartRate / (1 + diaBP)` *(same as above in current notebook)*                 | Kept for reproducibility; revisit definition                 |
| `chol_edu_ratio`        | `totChol / (1 + education)`                                                     | Simple socioeconomic normalization                           |
| `lifestyle_index`       | `education - currentSmoker - (BMI / 10)`                                        | Toy composite; higher ≈ “healthier”                          |

All engineered features are added **after** the train/test split to avoid information leakage.

---

## Preprocessing

- **Missing values:** dropped (`dropna()`), to keep the pipeline simple and observable in class.  
- **Train/Test split:** 80/20 (`train_test_split(..., test_size=0.2, random_state=42)`).  
- **Scaling:** numerical features standardized with **`StandardScaler`** inside a **`ColumnTransformer` + `Pipeline`**.  
  - **Formula (per feature):**  
    \[
    z = \frac{x - \mu_{\text{train}}}{\sigma_{\text{train}}}
    \]
  - Only means/standard deviations from the **training set** are used and then applied to the test set.

No one-hot encoding is needed here (the notebook treats all remaining fields as numeric).

---

## Models

The notebook trains and compares several standard classifiers:

- **Logistic Regression**
- **Support Vector Classifier (SVC)**
- **k-Nearest Neighbors (k-NN)**
- **Decision Tree**
- **Random Forest**

---

## Evaluation

For each model, we report:

- **Accuracy**
- **Precision**
- **Recall**
- **F1-score**
- **ROC-AUC**
- **Confusion Matrix**

These are computed on the **held-out test set**. Plots compare model performance side-by-side.

---

## How to Run

1. **Environment**
   - Python 3.9+ recommended
   - Install dependencies:
     ```bash
     pip install -r requirements.txt
     ```

2. **Data**
   - Place `framingham.csv` in the project root (or update the path in the notebook).

3. **Notebook**
   - Open and run: `framingham_ML 4.ipynb`
   - Execute all cells in order.

---

## Repository Structure

```
.
├── framingham_ML 4.ipynb      # Main analysis notebook
├── framingham.csv             # Input data (not tracked if large/private)
├── requirements.txt           # Dependencies
└── README.md                  # This file
```

---

## Limitations

- **No imputation** and **no resampling**: we deliberately keep the pipeline simple to teach failure modes and metric interpretation under real-world class imbalance.  
- Some engineered features may be redundant in the current draft; we preserved them to reflect the exact experiment trace.

---

## Roadmap (Future Work)

- **Data expansion:** Add more **real-world samples** to increase minority class size.
- **Threshold tuning & calibration**
- **Cost-sensitive learning**
- **Fairness & subgroup analysis**
- **Robust pipelines** with imputation and feature selection

---

## Ethics & Disclaimer

This project is **educational**. It is **not** a medical device and **must not** be used for clinical decisions. Any insights are illustrative and require proper clinical validation.

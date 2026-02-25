# # Practical Lab 2: Multivariate Linear Regression, Non-Parametric Models and Cross-Validation
### Diabetes Progression Modeling using the Scikit-Learn Dataset

**Student Name:** Haibo Yuan  
**Student ID:** 9010929  

---

## 📌 Objective

The objective of this lab is to build machine learning models that predict diabetes disease progression one year after baseline using the Scikit-Learn Diabetes dataset.

The goal is to simulate a screening tool that could assist physicians in identifying patients at risk of worsening health outcomes.

---

## 📊 Dataset

The analysis uses the built-in **Scikit-Learn Diabetes dataset**, which contains:

- 442 patient records
- 10 baseline health measurements:
  - age
  - sex
  - bmi
  - bp
  - s1–s6 (serum measurements)
- Target variable:
  - Disease progression one year after baseline

All features are standardized.

---

## 🧠 Methodology

The lab follows a structured machine learning workflow:

### Part 1 — Data Understanding
- Problem framing
- Exploratory Data Analysis (EDA)
- Data cleaning verification
- Train / Validation / Test split (75% / 10% / 15%)

---

### Part 2 — Univariate Modeling (BMI)
Polynomial regression models (degree 0–5) were built using BMI as the only predictor.

Models were evaluated using:
- R²
- MAE
- MAPE

Best model selected: **Degree 5 Polynomial**

Additional analysis included:
- Visualization of model fit
- Equation extraction
- Example prediction
- Trainable parameter analysis

---

### Part 3 — Multivariate Modeling
Models using all features were developed:

| Model Type | Variants |
|------------|---------|
| Polynomial | Degree 2, Degree 3 |
| Decision Trees | Depth 3, Depth 5 |
| kNN | k = 3, k = 7 |
| Logistic Regression | C = 1, C = 0.1 |

Models were compared using validation performance.

---

## 📈 Key Findings

- BMI alone provides moderate predictive power.
- Multivariate Polynomial Degree 2 achieved the best validation performance.
- Higher complexity models may overfit.
- kNN performed reasonably well by leveraging similarity.
- Logistic Regression demonstrated usefulness for risk classification.

---

## ⚠️ Limitations

- BMI-only models showed limited generalization.
- Disease progression is influenced by multiple health indicators.
- Small dataset size impacts model stability.

---

## 📌 Conclusion

The results highlight the importance of multivariate modeling in predicting disease progression.

While single-feature models capture basic trends, combining multiple health indicators leads to improved predictive capability.

---

## 📚 References

Scikit-Learn Diabetes Dataset  
https://scikit-learn.org/stable/datasets/toy_dataset.html#diabetes-dataset
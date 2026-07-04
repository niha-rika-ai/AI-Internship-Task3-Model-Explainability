# Model Fairness, Bias and Explainability using SHAP

## Project Overview

This project analyzes the interpretability, fairness, and potential bias of a Customer Churn Prediction model developed using a Random Forest Classifier.

The model is explained using SHAP (SHapley Additive exPlanations), which provides both global and local explanations of predictions. Additionally, fairness analysis is performed across sensitive demographic groups to evaluate whether the model exhibits bias.

---

## Objective

- Train a Random Forest classifier for Customer Churn Prediction.
- Explain model predictions using SHAP.
- Compute feature importance.
- Analyze fairness across Gender and Senior Citizen groups.
- Recommend practical mitigation strategies to improve fairness.

---

## Dataset

IBM Telco Customer Churn Dataset

- Records: 7043
- Features: 21
- Target Variable: Churn

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SHAP
- Jupyter Notebook

---

## Project Structure

```
AI-Internship-Task3-Model-Explainability/

│
├── notebook/
├── data/
├── images/
├── report/
├── README.md
└── requirements.txt
```

---

## Workflow

1. Data Loading
2. Data Preprocessing
3. Model Training
4. Feature Importance
5. SHAP Explainability
6. Fairness Analysis
7. Bias Mitigation
8. Conclusion

---

## Visualizations

The notebook includes:

- Confusion Matrix
- Feature Importance
- SHAP Beeswarm Plot
- SHAP Bar Plot
- SHAP Waterfall Plot
- Gender Fairness Analysis
- Senior Citizen Fairness Analysis

---

## Results

The Random Forest model achieved good predictive performance.

SHAP analysis identified the most influential features affecting customer churn predictions.

Bias analysis across Gender and Senior Citizen groups showed comparable model performance with only minor differences, indicating limited evidence of demographic bias.

---

## Future Improvements

- Use Fairlearn or AIF360 for advanced fairness metrics.
- Compare SHAP with LIME explanations.
- Apply fairness-aware learning techniques.
- Evaluate additional sensitive attributes.

---

## Author

**Niharika Tiwari**

AI Internship – Alfido Tech
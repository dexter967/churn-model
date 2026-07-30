# Customer Churn Prediction – Model Optimization

## Name
**Abhijith A Kurup**

## MUID
**abhijitha-8@mulearn**

---

# Project Overview

Customer churn prediction is an important classification problem that helps businesses identify customers who are likely to discontinue using their services. By accurately predicting churn, organizations can take proactive measures to improve customer retention and reduce revenue loss.

In this project, a machine learning classification model was developed to predict customer churn. A baseline model was first created and then optimized using hyperparameter tuning. The performance of both models was compared using standard evaluation metrics, and feature importance analysis was performed to identify the factors that contribute most to customer churn.

---

# Project Objectives

- Build a baseline classification model.
- Improve model performance through optimization techniques.
- Compare the baseline and optimized models.
- Identify the most important features influencing churn.
- Draw meaningful business insights from the results.

---

# Dataset

The project uses two datasets:

- **Training Dataset** – Used to train the classification model.
- **Testing Dataset** – Used to evaluate model performance.

The target variable is:

- **Churn**

---

# Project Workflow

## 1. Data Loading

- Imported the training and testing datasets.
- Verified dataset dimensions.
- Explored the overall structure.

---

## 2. Data Preprocessing

The following preprocessing steps were performed:

- Checked for missing values.
- Filled missing numerical values using the median.
- Filled missing categorical values using the most frequent value.
- Encoded categorical variables using Label Encoding.
- Standardized numerical features using StandardScaler.

---

## 3. Baseline Model

A **Random Forest Classifier** was used as the baseline model because it performs well on structured classification datasets and handles feature interactions effectively.

The baseline model was trained using default parameters and evaluated on the testing dataset.

Evaluation metrics included:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

# Model Optimization

To improve prediction performance, hyperparameter tuning was performed using **GridSearchCV**.

The following parameters were optimized:

- Number of Estimators (`n_estimators`)
- Maximum Tree Depth (`max_depth`)
- Minimum Samples Split (`min_samples_split`)
- Minimum Samples Leaf (`min_samples_leaf`)

Cross-validation was used to identify the best parameter combination.

---

# Evaluation Metrics

Both baseline and optimized models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

These metrics helped compare the overall performance of the models.

---

# Feature Importance Analysis

The optimized Random Forest model was used to determine the importance of each feature.

The top important features were visualized using a horizontal bar chart, allowing better interpretation of the factors affecting customer churn.

---

# Important Observations

- The dataset required preprocessing before model training.
- Label encoding successfully transformed categorical variables into numerical values.
- Feature scaling improved consistency across numerical features.
- Random Forest produced reliable classification results.
- Hyperparameter tuning improved the model's predictive capability.
- Feature importance analysis highlighted the variables that contributed most to customer churn prediction.

---

# Model Improvements

Compared to the baseline model, the optimized model demonstrated:

- Improved prediction accuracy
- Better generalization
- More balanced Precision and Recall
- Higher F1-Score
- Reduced classification errors

Hyperparameter optimization significantly enhanced the model's overall performance.

---

# Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# Repository Structure

```
Customer-Churn-Prediction/
│
├── model_optimization.ipynb
├── customer_churn_predictions.csv
├── optimized_customer_churn_model.pkl
├── README.md
└── dataset files
```

---

# Results

The optimized Random Forest classifier outperformed the baseline model across multiple evaluation metrics. GridSearchCV successfully identified better hyperparameters, resulting in a more accurate and robust churn prediction model.

The feature importance analysis also provided valuable insights into the variables that most strongly influence customer churn.

---

# Final Conclusion

This project demonstrates the complete workflow of building and optimizing a machine learning classification model for customer churn prediction.

Starting with data preprocessing, a baseline Random Forest classifier was developed and later improved using hyperparameter tuning. The optimized model achieved better predictive performance while maintaining good generalization on unseen data.

The project highlights the importance of model optimization and feature importance analysis in developing practical machine learning solutions for customer retention. These insights can help businesses identify customers at risk of leaving and implement targeted retention strategies.

---

# Future Improvements

- Experiment with XGBoost and LightGBM.
- Apply SMOTE for handling class imbalance.
- Perform advanced feature engineering.
- Use RandomizedSearchCV for faster optimization.
- Deploy the model as a web application using Streamlit or Flask.


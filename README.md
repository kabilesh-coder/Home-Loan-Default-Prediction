# Home Loan Default Prediction 🏦

## Project Overview
This project focuses on predicting whether a customer will default on a home loan using machine learning classification techniques. The dataset is large and imbalanced, making model selection and performance evaluation critical.

## Problem Type
- Binary Classification
- Target Variable: Loan Default (Yes / No)

## Dataset
- Large-scale dataset with significant class imbalance
- Preprocessing included:
  - Handling missing values
  - Feature scaling
  - Class balancing using resampling techniques

## Models Implemented
1. Logistic Regression (Final Model)
2. Random Forest Classifier
3. Decision Tree Classifier

> Advanced ensemble models like Random Forest and Gradient Boosting were tested but required high computational resources due to the dataset size.

## Model Comparison & Selection
- Logistic Regression provided stable performance with faster training time
- Achieved good balance between accuracy, precision, and recall
- Chosen as the final model for deployment suitability

## Final Model Performance
- Accuracy: ~84%
- Model generalizes well on unseen test data
- Suitable for real-time prediction use cases

## Model Deployment
- The trained model is saved using joblib
- Reloaded successfully and tested on unseen test data (sanity check passed)

## Tools & Libraries Used
- Python
- Pandas, NumPy
- Scikit-learn
- Joblib
- Jupyter Notebook

## Future Work
* Apply advanced hyperparameter tuning with better hardware
* Use SHAP / LIME for deeper model explainability
* Deploy the model using Flask or FastAPI
* Add real-time prediction interface

## Conclusion
This project demonstrates a complete end-to-end machine learning pipeline for loan default prediction. Despite large data constraints, an efficient and reliable model was successfully built and validated, making it ready for real-world deployment.

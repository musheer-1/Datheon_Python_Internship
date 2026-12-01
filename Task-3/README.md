Predictive Customer Churn Classifier
Task 3 -- Random Forest & XGBoost

Project Overview
This project builds machine learning classifiers to predict customer churn using telecom subscription records. It focuses on handling severe class imbalance and optimizing the ROC-AUC score to identify customers who are likely to leave the service.

Problem Statement
Train an ensemble machine learning model to predict customer churn using telecom subscription records.
The project requirements are: - Preprocess categorical features using OneHotEncoder. - Balance class distributions using SMOTE or class weighting. - Train Random Forest and XGBoost classifiers. - Evaluate model performance using the ROC-AUC curve. - Aim for ROC-AUC greater than 80%.

Dataset
Dataset: Telco Customer Churn
Data type: Telecom customer subscription records
Target: Customer churn
Use the dataset or starter file provided for this internship task. Check the actual column names and target labels before running the notebook.

Technologies and Libraries
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Imbalanced-learn (SMOTE)
XGBoost
Jupyter Notebook

Suggested Technical Approach
1. Load the Dataset
Load the Telco Customer Churn dataset and inspect the first few rows, column names, data types, and dataset shape.
2. Data Preprocessing
Convert TotalCharges to numeric.
Handle missing or null values.
Encode categorical features using OneHotEncoder.
Separate input features and the churn target.
3. Handle Class Imbalance
Balance the target classes using either: - SMOTE: Generates synthetic samples for the minority class. - Class weighting: Gives greater importance to the minority class during model training.
Apply resampling only to the training data to avoid data leakage.
4. Train Machine Learning Models
Train and compare: - Random Forest Classifier: An ensemble of decision trees. - XGBoost Classifier: A gradient boosting model.
Use cross-validation during model development.
5. Model Evaluation
Evaluate the classifiers using ROC-AUC. Plot ROC-AUC curves to compare their ability to distinguish churn and non-churn customers.
The task specifies a target ROC-AUC score of greater than 80%. Report the actual score obtained after running the notebook; do not assume the target has been achieved.
6. Feature Importance
Extract and display the top 10 most influential features to understand which customer attributes contribute most to churn prediction.

Expected Deliverable
A Jupyter Notebook (.ipynb) containing: - Data preprocessing. - Handling of missing values. - Categorical feature encoding. - Class balancing using SMOTE or class weighting. - Random Forest and XGBoost model training. - ROC curve and ROC-AUC evaluation. - Confusion matrix. - Top 10 feature importance bar chart.

How to Run
Install the required Python libraries.
Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab.
Place the provided dataset or starter file in the location expected by the notebook.
Run all notebook cells from top to bottom.

Install dependencies with:
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost jupyter

Project Structure
Task-3-Customer-Churn-Classifier/
│
├── README.md
├── customer_churn_classifier.ipynb
└── dataset/
    └── telco_customer_churn.csv
The filenames and folder structure above are suggested. Update them to match the actual starter files used in your project.
Conclusion
This project uses Random Forest and XGBoost to predict customer churn from telecom subscription data. It addresses class imbalance, compares classifier performance using ROC-AUC, and identifies important churn-related features. The final notebook should include the ROC curve, confusion matrix, and feature importance chart, along with the actual evaluation results.

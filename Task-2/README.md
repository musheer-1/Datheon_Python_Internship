Real Estate Housing Price Prediction

Task 2 -- Ridge & Lasso Regression
Project Overview
This project predicts median house values using the California Housing dataset. It applies regression techniques, feature engineering, data preprocessing, and model evaluation to compare Ordinary Least Squares (OLS), Ridge (L2), and Lasso (L1) regression models.

Problem Statement
Build an end-to-end regression pipeline that predicts median house prices. The project focuses on: - Handling missing values. - Creating interaction features. - Identifying and handling multicollinearity. - Training and comparing OLS, Ridge, and Lasso models. - Evaluating model performance using RMSE, MAE, and R². - Analyzing prediction errors through visualizations.

Dataset
Dataset: California Housing
Target: Median house value
Task type: Regression
The dataset should be loaded using the source or starter file provided for the internship task. Check the dataset columns and target name before running the notebook.

Technologies and Libraries
Python
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook

Project Workflow
1. Load the Dataset
Load the California Housing dataset and inspect its rows, columns, data types, and summary statistics.
2. Exploratory Data Analysis
Check missing values.
Study feature distributions.
Create a correlation heatmap.
Identify highly correlated features.
3. Data Preprocessing
Impute missing numerical values.
Encode categorical variables, if present.
Standardize continuous numerical features.
Split the data into training and testing sets.
4. Feature Engineering
Create useful interaction features where appropriate. Review feature correlations to identify possible multicollinearity.
5. Train Regression Models
Train and compare: - Ordinary Least Squares (OLS): Linear regression baseline. - Ridge Regression (L2): Uses L2 regularization to reduce large coefficients. - Lasso Regression (L1): Uses L1 regularization and can reduce some coefficients to zero.
6. Hyperparameter Tuning
Use GridSearchCV to test multiple alpha values for Ridge and Lasso. Select the best parameters using cross-validation on the training data.
7. Model Evaluation
Evaluate each model on the test set using:
Metric     Meaning
RMSE       Root Mean Squared Error; penalizes larger errors MAE        Mean Absolute Error; average absolute prediction error R² Score   Measures how much target variation the model explains
Compare all three models using the same test data. Do not add performance values until the notebook has been executed.
8. Visualizations
Include: - Correlation heatmap. - Actual vs. predicted values plot. - Residual distribution plot.
Residuals are the differences between actual and predicted values.

Expected Deliverable
A Jupyter Notebook (.ipynb) containing: - Data preprocessing and feature engineering. - OLS, Ridge, and Lasso model training. - Ridge and Lasso hyperparameter tuning. - RMSE, MAE, and R² comparison. - Actual vs. predicted plot. - Residual distribution analysis.

How to Run
Install the required libraries.
Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab.
Place the required dataset or starter file in the notebook's expected location.
Run the notebook cells from top to bottom.

Install dependencies with:
pip install numpy pandas matplotlib seaborn scikit-learn jupyter

Project Structure
Task-2-Real-Estate-Housing-Price-Prediction/
│
├── README.md
├── housing_price_prediction.ipynb
└── dataset/
    └── california_housing.csv
    
The notebook and dataset filenames/folder shown above are suggested names. Adjust them to match the files used in your project.

Conclusion
This project compares OLS, Ridge, and Lasso regression for California housing price prediction. The evaluation metrics and residual plots help assess prediction accuracy and understand model errors. The best-performing model should be identified after running the notebook and reviewing the test results.

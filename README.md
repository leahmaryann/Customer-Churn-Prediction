# Predicting Telco Customer Churn

## Project Overview
This project analyses customer data from a telecommunications company to predict whether a customer is likely to churn (leave the service). The analysis combines exploratory data analysis, feature engineering, multicollinearity handling, and machine learning models to identify the key factors driving customer churn.

### Project Objectives
- Understand the structure and characteristics of the dataset  
- Explore relationships between customer attributes and churn  
- Detect and handle multicollinearity among predictors  
- Build and compare machine learning models for churn prediction  
- Evaluate model performance using accuracy, precision, recall, and confusion matrices  

The analysis was performed using Python and various data science libraries.

---

## Dataset
The dataset contains customer-level information for a telecommunications provider. Each row represents a single customer and whether they churned.
---

## Data Cleaning and Preparation
The following preprocessing steps were completed:

- Replaced blank strings with missing values  
- Converted `TotalCharges` to numeric format  
- Removed rows with missing values  
- Dropped non-informative identifier column (`customerID`)  
- Encoded categorical variables using one-hot encoding  
- Converted target variable (`Churn`) to binary numeric format  
- Scaled numerical features using MinMax scaling  

---

## Exploratory Data Analysis
Exploratory analysis was performed to identify patterns and relationships in the data.

### Key EDA Steps
- Correlation analysis using heatmaps  
- Variance Inflation Factor (VIF) calculation to detect multicollinearity  
- Distribution analysis of customer tenure  
- Scatter plots exploring relationships between charge variables  
- Boxplots comparing churned vs non-churned customers  

### Important Insights
- Customers with short tenure are significantly more likely to churn  
- MonthlyCharges and TotalCharges show strong positive correlation  
- Tenure and TotalCharges are strongly correlated  
- Churned customers typically have much shorter tenures  
- Multicollinearity exists among charge-related variables  

---

## Feature Selection and Multicollinearity Handling
Multicollinearity was identified using correlation matrices and VIF scores.

The following steps were taken:
- Removed variables with extremely high or infinite VIF values  
- Dropped redundant dummy variables related to "No internet service"  
- Removed `MonthlyCharges` due to strong multicollinearity  
- Retained `TotalCharges` and tenure as they better capture customer lifetime value  

---

## Model Development

### Models Used
- Logistic Regression  
- Random Forest Classifier  

### Target Variable
- **Churn** (1 = Churned, 0 = Not Churned)

### Train-Test Split
- 75% Training Data  
- 25% Testing Data  
- Stratified sampling used to maintain churn distribution  

---

## Model Evaluation

### Performance Metrics Used
- Accuracy  
- Confusion Matrix  
- Precision  
- Recall  

### Model Performance Summary
- Logistic Regression Accuracy: **~80.5%**  
- Random Forest Accuracy: **~79.1%**

### Key Observations
- Random Forest performed slightly better at identifying non-churned customers  
- Logistic Regression performed better at identifying churned customers  
- Logistic Regression achieved higher recall, making it more suitable for churn detection  

---

## Key Findings
- Tenure is one of the strongest predictors of churn  
- Customers with short tenure are significantly more likely to churn  
- Charge-related variables strongly influence churn but require multicollinearity handling  
- Logistic Regression is preferred when the goal is churn prevention  
- Random Forest reduces unnecessary intervention by lowering false positives  

---

## Tools and Libraries Used
- Python  
- pandas – Data manipulation  
- numpy – Numerical computing  
- matplotlib – Plotting  
- seaborn – Data visualisation  
- scikit-learn – Machine learning and model evaluation  
- statsmodels – Multicollinearity analysis and VIF calculation  

---

## Project Files
- `Telco_Customer_Churn.ipynb` – Jupyter Notebook containing full analysis and models    
- `Telco-Customer-Churn.csv` – Dataset used in the project  

---

## How to Run the Project
1. Ensure `Telco-Customer-Churn.csv` is in the project directory  
2. Open `Telco_Customer_Churn.ipynb` using Jupyter Notebook  
3. Run all cells sequentially to reproduce the analysis and results   

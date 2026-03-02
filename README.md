# Customer Churn Early Warning System

## Project Overview
This project builds a machine learning model to predict customer churn for a telecom company.  
The objective is to proactively identify customers who are likely to leave and support retention strategies.

## Business Problem
Customer churn directly impacts revenue and profitability.  
By predicting which customers are at high risk of leaving, the company can take preventive actions such as targeted promotions or contract incentives.

## Dataset
- Telco Customer Churn dataset  
- 7,043 customers  
- Features include demographics, services subscribed, contract type, tenure, and billing information.

## Project Structure
data/
│ ├── raw/ # Original dataset
│ ├── processed/ # Cleaned/processed data
notebooks/
│ ├── eda.ipynb # Exploratory Data Analysis
│ ├── modeling.ipynb # Model training & evaluation


## Approach
1. Data Cleaning  
   - Converted `TotalCharges` to numeric  
   - Handled missing values  
   - Removed unnecessary columns  

2. Feature Engineering  
   - Encoded categorical variables  
   - Created tenure groups  

3. Exploratory Data Analysis  
   - Churn distribution  
   - Churn by contract type  
   - Churn by tenure  
   - Correlation analysis  

4. Model Development  
   - Logistic Regression  
   - Feature scaling  
   - Class imbalance handling  

5. Model Evaluation  
   - Accuracy  
   - Recall (Churn class)  
   - ROC AUC Score  

## Results
- **Accuracy:** 78.1%  
- **Recall (Churn):** 64%  
- **ROC AUC:** 0.83  

The model successfully identifies a majority of churners while maintaining strong overall predictive performance.

## Key Insights
- Customers with short tenure are more likely to churn.
- Higher monthly charges are associated with increased churn.
- Two-year contracts significantly reduce churn risk.
- Fiber optic customers show higher churn probability.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Future Improvements
- Compare with Random Forest and Gradient Boosting
- Hyperparameter tuning with GridSearchCV
- Build a full sklearn Pipeline
- Deploy model as an API
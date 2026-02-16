# Customer Churn Prediction

## Overview
This project builds a machine learning solution to predict customer churn using contract, service, and customer-level data. The objective is to identify customers at risk of churning early enough to support targeted retention strategies and reduce customer attrition.

## Data
The dataset includes customer attributes related to contracts, services, and billing behavior, such as tenure, monthly charges, total charges, contract type, and internet service. The target variable indicates whether a customer churned.

## Project Structure
This repository is organized into three notebooks:

- **01_eda.ipynb** – Exploratory data analysis and initial insights
- **02_modeling.ipynb** – Model training, evaluation, and selection
- **03_report.ipynb** – Project recap, challenges encountered, and final conclusions

## Methodology
A baseline Logistic Regression model was used to establish an initial performance benchmark. A CatBoost classifier was then trained using raw categorical features with explicitly specified categorical columns. Model performance was evaluated primarily using AUC-ROC due to moderate class imbalance, with accuracy reported as a supporting metric.

## Results
- **Logistic Regression (baseline):** AUC-ROC ≈ 0.85  
- **CatBoost (final model):** AUC-ROC ≈ 0.93, Accuracy ≈ 0.88  

The CatBoost model significantly outperformed the baseline and demonstrated strong performance on structured customer data.

## Key Insights
Feature importance analysis identified the most influential churn drivers:
- Total charges  
- Customer tenure  
- Contract type  
- Monthly charges  
- Internet service type  

These findings highlight the importance of pricing structure, long-term engagement, and service characteristics in customer churn behavior.

## Conclusion
Customer churn can be effectively predicted using customer, contract, and service data. The final model shows strong potential for early churn detection and can support data-driven retention strategies such as personalized offers, contract adjustments, and proactive customer outreach.

## Dataset

The dataset used for this project is not included in this repository.

To run the notebooks:
1. Create a folder named `data/`
2. Place the `final_provider/` folder inside `data/`
3. Ensure the following files are available:
   - contract.csv
   - personal.csv
   - internet.csv
   - phone.csv
4. Run the notebooks in order (EDA → Modeling → Report)

## How to Run
Run the notebooks in the following order:
1. `01_eda.ipynb`
2. `02_modeling.ipynb`
3. `03_report.ipynb`

Recommended environment: Python 3.x with standard data science libraries (pandas, numpy, scikit-learn, catboost).

Note: Data files are excluded using .gitignore.
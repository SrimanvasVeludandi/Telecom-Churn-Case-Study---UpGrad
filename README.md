# Telecom Customer Churn Prediction

An academic data science case study completed as part of the UpGrad program. The notebook investigates churn among high-value telecom customers and explores how historical usage and recharge patterns can identify customers at risk of leaving.

## What the notebook covers

- Defines a high-value customer segment using the 70th percentile of average recharge in the initial two months.
- Creates a churn outcome using call and data inactivity in month four, then separates prediction features from the outcome period to reduce target leakage.
- Explores missing values, recharge behavior, usage patterns and engineered features with pandas, NumPy, Matplotlib and seaborn.
- Experiments with class balancing (SMOTE), dimensionality reduction (PCA), logistic regression, random forest and grid-search model selection.
- Examines classification performance using confusion matrices, classification reports and ROC-AUC.

## Repository contents

- [Analysis notebook](./telecom-churn-case-study-9ed80c.ipynb)
- [Data dictionary](./Data%2BDictionary-%2BTelecom%2BChurn%2BCase%2BStudy%20%281%29.xlsx)

## Reproduce the analysis

The original notebook was developed in a Kaggle Python environment. It references `/kaggle/input/telecom-churn/telecom_churn_data.csv`. The raw dataset is not distributed in this repository; obtain it from the original course/dataset provider and change the read_csv path as needed.

Create a compatible Jupyter environment with numpy, pandas, matplotlib, seaborn, scikit-learn and imbalanced-learn, open the notebook and run cells in order. Some APIs in the original notebook may require an older compatible dependency version or modernization.

## Limitations

This is a learning project, not a deployed churn service. No current benchmark is claimed because the data and dependency versions have not been reproduced here. Before operational use, validate time-based splits, class-balancing placement, leakage controls and calibration against a holdout dataset.

[Back to project portfolio](https://github.com/SrimanvasVeludandi/Srimanvas-Resume)

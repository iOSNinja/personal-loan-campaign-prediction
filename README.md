# Personal Loan Campaign — Loan Acceptance Prediction (Classification)

> Decision Tree classification model predicting which liability (depositor) customers will accept a personal loan for AllLife Bank, with hyperparameter tuning, tree pruning, and feature-importance-driven targeting recommendations.


**Status:** ✅ Your own end-to-end project (AllLife Bank case). Notebook complete.


## Overview

AllLife Bank has a large base of **liability customers (depositors)** but few **asset customers (borrowers)**. A previous campaign converted depositors to personal-loan customers at a ~9% success rate. The marketing team wants to do better with sharper targeting. This project builds a model that identifies depositors with a high probability of accepting a personal loan, and explains which customer attributes drive that decision so marketing can focus its spend.


## At a glance

- **Problem type:** Supervised Binary Classification
- **Target:** `Personal_Loan` — 1 = accepted the loan, 0 = did not.
- **Primary metric(s):** **Recall (primary)** — catch likely buyers (minimize false negatives); plus Precision, F1, Accuracy and confusion matrix.
- **Tech stack:** Python · pandas · NumPy · scikit-learn · matplotlib · seaborn


## Dataset

`Loan_Modelling.csv` (~0.2 MB, 5,000 customers). Features: `Age`, `Experience`, `Income`, `ZIP Code`, `Family`, `CCAvg` (avg monthly credit-card spend), `Education` (1=Undergrad, 2=Graduate, 3=Advanced), `Mortgage`, `Securities_Account`, `CD_Account`, `Online`, `CreditCard`, and the target `Personal_Loan`.


## Implementation walkthrough

Documented from the project notebook:

- **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`.
- **Data overview & sanity checks:** types, summary stats; drop non-predictive identifiers (`ID`, `ZIP Code`) and handle the negative `Experience` values.
- **EDA:** univariate & bivariate analysis answering the guiding questions — mortgage distribution & outliers, credit-card ownership counts, attributes most correlated with `Personal_Loan`, and how loan interest varies with age and education.
- **Preprocessing:** missing-value/outlier treatment, feature engineering, encoding categoricals, train/test split.
- **Model evaluation criterion:** the costly error is a **False Negative** (missing a customer who would have taken the loan) → optimize **Recall**.
- **Model building:** **Decision Tree classifier** as the core model.
- **Model improvement:** hyperparameter tuning (e.g. `GridSearchCV`) and **cost-complexity pruning (`ccp_alpha`)** to control overfitting; compare tuned vs. pruned trees.
- **Interpretation:** visualize the tree and read **feature importance** (Income, Education, Family, CCAvg typically dominate).
- **Output:** actionable targeting recommendations for the marketing team.


## Repository structure

```
personal-loan-campaign-prediction/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
├── data/
```


## How to run

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook   # open the notebook in notebooks/
```


## License

Private project — Not licensed for distribution.

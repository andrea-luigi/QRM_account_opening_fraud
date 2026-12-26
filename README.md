# Fraud screening at bank account opening (QRM exam project)

Code for the exam paper "Is Opacity the Price of Accuracy? Gradient Boosting, a Transparent Challenger and the
Governance of Fraud Screening at Bank Account Opening" (Quantitative Risk Management - An Application of Machine
Learning, CBS, Fall 2026).

## How to run
1. Download `Base.csv` from the Bank Account Fraud dataset on Kaggle:
   https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022
2. Put it in the `data/` folder (`data/Base.csv`).
3. `pip install -r requirements.txt` (Python 3.13 was used).
4. Run `QRM_account_opening_fraud.ipynb` from top to bottom (about 40 minutes on a 4-core laptop).

The notebook writes every number used in the paper to `results/results.json` and the figures to `figures/`.
The data are not included in this repository (licence: see the Kaggle page).

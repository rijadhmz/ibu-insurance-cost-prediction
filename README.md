# Predicting Medical Insurance Charges

IBU 511 Machine Learning, final project. Author: Rijad Hamzić.

## What this project does
It predicts yearly medical insurance charges (in USD) from age, sex, BMI, number of children, smoker status and region. A baseline, linear regression, linear regression with interactions, a random forest, gradient boosting and a tuned random forest are compared. Each model is tested on 30 random 80/20 splits of the data.

## Data
Kaggle, "Medical Cost Personal Datasets": https://www.kaggle.com/datasets/mirichoi0218/insurance
File: `insurance.csv` (1,338 rows, 1,337 after removing one duplicate).

## How to run
1. Put `insurance.csv` in the same folder as `insurance_analysis.ipynb`. In Google Colab, upload it in the Files panel on the left.
2. Open the notebook and choose Run all.
3. Wait about 15 minutes.

Packages are listed in `requirements.txt` (Python 3.13.18, scikit-learn 1.6.1).

## What it produces
Result tables (`.csv`) and figures (`.png`) are saved in the same folder: the model comparison, feature importance, learning curve, predicted versus actual values and the largest errors.

## Files
- `insurance_analysis.ipynb`: the full analysis, run top to bottom.
- `analysis_simple.py`: the same analysis as a plain script.
- `requirements.txt`: required packages.

#  Predicting Medical Insurance Charges

IBU 511 Machine Learning, final project. Author: Rijad Hamzić.

## What this project does
It predicts yearly medical insurance charges (in USD) from age, sex, BMI, number of children, smoker status and region. A baseline, linear regression, linear regression with interactions, a random forest, gradient boosting and a tuned random forest are compared. Each model is tested on 30 random 80/20 splits of the data.

## Data
Kaggle, "Medical Cost Personal Datasets": https://www.kaggle.com/datasets/mirichoi0218/insurance
File: `insurance.csv` (1,338 rows, 1,337 after removing one duplicate).

## How to run
1. Open `code/insurance_analysis.ipynb` (Google Colab or Jupyter). The data file `code/insurance.csv` must be in the same folder as the notebook. In Google Colab, upload it in the Files panel on the left.
2. Choose Run all.
3. Wait about 15 minutes.

Packages are listed in `requirements.txt` (Python 3.13.18, scikit-learn 1.6.1).

## What it produces
Result tables (`.csv`) and figures (`.png`) are saved in the same folder as the notebook. The saved copies from the final run are in `results/`: the model comparison, feature importance, learning curve, predicted versus actual values and the largest errors.

## Folders
- `code/`: `insurance_analysis.ipynb` (the full analysis, run top to bottom) and `insurance.csv` (the data).
- `results/`: result tables and figures from the final run.
- `paper/`: the final paper (PDF and Word).
- `slides/`: the presentation.
- `requirements.txt`: required packages.

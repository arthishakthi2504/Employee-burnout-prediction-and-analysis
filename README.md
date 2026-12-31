# Employee Burnout Analysis and Prediction

## Problem
Predict an employee’s Burn Rate (0 to 1) and find the factors most strongly linked with burnout, so that organisations can offer support early.

## Data
22,750 employee records with 9 columns. Rows without a Burn Rate (1,124) were removed.

## Method
1. Cleaned the data and turned the joining date into tenure.
2. Explored it with charts.
3. Split it 80/20, with imputing, encoding and scaling inside a pipeline to avoid data leakage.
4. Compared a baseline, Linear Regression, Random Forest and Gradient Boosting using 5-fold cross-validation.
5. Tuned Gradient Boosting and evaluated it on the test set.

## Results (test set)
| MAE | RMSE | R² |
|---|---|---|
| 0.046 | 0.059 | 0.910 |

The most important features are Mental Fatigue Score, Resource Allocation and Designation.

## Recommendations
- Offer voluntary, confidential check-ins for employees showing mental fatigue.
- Review workloads regularly.
- Offer work-from-home where the role allows.

## How to run
1. `pip install -r requirements.txt`
2. Place `2_Dataset_Workforce_Wellness_Analytics.xlsx` in the same folder as the notebook.
3. Run `jupyter notebook Employee_Burnout_Prediction.ipynb` and run all cells.

## Responsible use
Predictions are for supporting employees, never to punish or rank them. The results show links, not causes.

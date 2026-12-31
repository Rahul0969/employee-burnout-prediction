# Employee Burnout Analysis and Prediction

Predicts an employee's Burn Rate (0 to 1) using regression.

## Data
22,750 records, 9 columns (employee_data.xlsx).

## Method
Cleaning, EDA, leakage-free pipeline, 5-fold CV on a baseline
and four models, tuned HistGradientBoosting.

## Test results
MAE 0.047 | RMSE 0.060 | R2 0.905

## Key factors
Mental Fatigue Score, then Resource Allocation and Designation.

## Run
pip install -r requirements.txt
Open the notebook and run all cells.

## Note
For supporting employees only, never for ranking or punishing them.

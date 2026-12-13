# Day 15 — Assignment 1: HR Employee Attrition Prediction (`MLPClassifier`)

## Objectives
Predict employee attrition from 7 specified HR features, benchmark an `MLPClassifier` against `DummyClassifier`, and deliver HR retention recommendations.

## Concepts Covered
- Target domain validation & EDA
- Leak-free `ColumnTransformer` preprocessing
- Baseline vs `MLPClassifier` evaluation & error analysis

## Files Included
- `code/hr_employee_attrition_mlp.ipynb`
- `data/WA_Fn-UseC_-HR-Employee-Attrition_16112026.csv`
- `output/`

## Dataset Information
`data/WA_Fn-UseC_-HR-Employee-Attrition_16112026.csv` (1,470 employee records).

## How to Execute
Execute `code/hr_employee_attrition_mlp.ipynb` from `code/`.

## Dependencies
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`

## Expected Outputs
- `output/hr_attrition_eda.png`
- `output/hr_attrition_confusion_matrix.png`
- `output/hr_attrition_metrics.csv`
- `output/hr_attrition_test_predictions.csv`

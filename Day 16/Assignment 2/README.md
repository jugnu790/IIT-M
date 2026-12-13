# Day 16 — Assignment 2: Banking Loan Default Risk Prediction (PyTorch NN)

## Objectives
Train a PyTorch neural network to predict `Loan_Default` (`Yes`/`No`) and identify key financial and behavioral borrower risk drivers.

## Concepts Covered
- Leak-free 70/15/15 stratified split & `ColumnTransformer`
- PyTorch MLP with early stopping & class weighting
- ROC/PR evaluation & permutation feature importance

## Files Included
- `code/banking_loan_default_nn.ipynb`
- `data/P2_Loan_Default_Risk_Dataset.xlsx`
- `output/`
- `report/Problem_Statement_2_Banking.docx`

## Dataset Information
`data/P2_Loan_Default_Risk_Dataset.xlsx` (50,000 loan applicant records).

## How to Execute
Execute `code/banking_loan_default_nn.ipynb` from `code/`.

## Dependencies
- `torch`
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `openpyxl`
- `joblib`

## Expected Outputs
- `output/banking_loan_default_target_distribution.png`
- `output/banking_loan_default_training_curves.png`
- `output/banking_loan_default_evaluation.png`
- `output/banking_loan_default_feature_importance.png`
- `output/banking_loan_default_test_metrics.csv`
- `output/banking_loan_default_permutation_importance.csv`
- `output/banking_loan_default_nn_model.pt`
- `output/banking_loan_default_preprocessor.joblib`

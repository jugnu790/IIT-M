# Day 16 — Assignment 1: Manufacturing Predictive Quality Inspection (PyTorch NN)

## Objectives
Train a PyTorch tabular neural network to predict `Quality_Status` (`Pass`/`Fail`) and quantify top manufacturing defect drivers.

## Concepts Covered
- Leakage exclusion (`Batch_ID`, `Defect_Type`)
- PyTorch MLP with BatchNorm, Dropout & weighted `BCEWithLogitsLoss`
- Early stopping & permutation importance

## Files Included
- `code/manufacturing_quality_nn.ipynb`
- `data/P1_Manufacturing_Quality_Inspection_Dataset.xlsx`
- `output/`
- `report/Problem_Statement_1_Manufacturing.docx`

## Dataset Information
`data/P1_Manufacturing_Quality_Inspection_Dataset.xlsx` (50,000 inspection records).

## How to Execute
Execute `code/manufacturing_quality_nn.ipynb` from `code/`.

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
- `output/manufacturing_quality_target_distribution.png`
- `output/manufacturing_quality_training_curves.png`
- `output/manufacturing_quality_evaluation.png`
- `output/manufacturing_quality_feature_importance.png`
- `output/manufacturing_quality_test_metrics.csv`
- `output/manufacturing_quality_permutation_importance.csv`
- `output/manufacturing_quality_nn_model.pt`
- `output/manufacturing_quality_preprocessor.joblib`

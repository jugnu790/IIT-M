# Day 13–14 — Assignment 3: SVM Python Programming & Industry Project

## Objectives
Implement 12 SVM experiments (including subgradient primal SVM from scratch) and a batch-aware manufacturing defect detection project.

## Concepts Covered
- Subgradient primal linear SVM
- RBF $(C, \gamma)$ grid search & kernel matching
- Cost thresholding, Platt/Isotonic calibration, One-Class SVM, SVR & GroupKFold stress testing

## Files Included
- `code/svm_python_and_industry_project.ipynb`
- `output/`

## Dataset Information
Synthetic geometric/imbalanced datasets generated reproducibly with `RANDOM_STATE = 42`.

## How to Execute
Execute `code/svm_python_and_industry_project.ipynb` from `code/`.

## Dependencies
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`

## Expected Outputs
- `output/svm_scratch_vs_sklearn.png`
- `output/svm_rbf_c_gamma_heatmap.png`
- `output/svm_industry_project_metrics.csv`

# IIT-M AI & Machine Learning Assignments

Comprehensive coursework repository for the IIT-M AI/ML program, organized cleanly by day and assignment with standardized code, data, output, report, and documentation directories.

---

## Repository Structure

Every coding and theoretical assignment follows a consistent modular layout:

```text
Day X/
    Assignment Y/
        code/       # Jupyter notebooks (.ipynb) and Python modules
        data/       # Input datasets (CSV, XLSX, JSON)
        output/     # Generated charts, cleaned datasets, metrics, saved models
        report/     # MCQ answers, problem summaries, theoretical deliverables
        README.md   # Assignment objectives, files, execution steps, and outputs
```

Course-wide assessments that span multiple topics without a single day mapping are organized under `Course Assessments/`, and the standalone MLOps project is located under `Assignment-4/`.

---

## Day-Wise Assignment Index

| Module | Assignments & Topics | Primary Deliverables |
|---|---|---|
| **Day 1** | [Assignment 1](Day%201/Assignment%201/README.md) — NumPy 2D & 3D Array Slicing | `code/numpy_array_slicing.ipynb` |
| **Day 2** | [Assignment 1](Day%202/Assignment%201/README.md) — 3D Arrays & Python Dictionaries | `code/python_basics_arrays_dictionaries.ipynb` |
| **Day 3** | [A1](Day%203/Assignment%201/README.md) Linear Algebra MCQs · [A2](Day%203/Assignment%202/README.md) LA for ML MCQs · [A3](Day%203/Assignment%203/README.md) Linear Systems · [A4](Day%203/Assignment%204/README.md) Dictionary Basics · [A5](Day%203/Assignment%205/README.md) Dictionary Cases & JSON · [A6](Day%203/Assignment%206/README.md) Nested University Dictionary | `code/` notebooks, `data/employees.json`, `report/` DOCX solutions |
| **Day 4** | [A1](Day%204/Assignment%201/README.md) Patient Clinical EDA · [A2](Day%204/Assignment%202/README.md) E-Commerce Sales · [A3](Day%204/Assignment%203/README.md) IoT Sensor Analysis · [A4](Day%204/Assignment%204/README.md) Customer/Order Analysis · [A5](Day%204/Assignment%205/README.md) LA MCQs · [A6](Day%204/Assignment%206/README.md) Probability MCQs · [A7](Day%204/Assignment%207/README.md) Statistics MCQs · [A8](Day%204/Assignment%208/README.md) Prob vs Stats MCQs | 4 full EDA pipelines (`data/`, `output/`) + 4 MCQ reports |
| **Day 5** | [A1](Day%205/Assignment%201/README.md) Probability & Stats · [A2](Day%205/Assignment%202/README.md) Tensors MCQs · [A3](Day%205/Assignment%203/README.md) Tensor Python Tasks · [A4](Day%205/Assignment%204/README.md) PCA MCQs | `code/Assignment_3_Tensor_Python.ipynb` + 3 MCQ reports |
| **Day 6** | [A1](Day%206/Assignment%201/README.md) PCA Theory MCQs · [A2](Day%206/Assignment%202/README.md) PCA from Scratch & Scikit-Learn | `code/Assignment_2_PCA.ipynb` + `report/` |
| **Day 7** | [A1](Day%207/Assignment%201/README.md) LDA MCQs · [A2](Day%207/Assignment%202/README.md) Python LDA MCQs · [A3](Day%207/Assignment%203/README.md) LDA from Scratch (Iris) · [A4](Day%207/Assignment%204/README.md) LDA Limitations · [A5](Day%207/Assignment%205/README.md) LDA vs PCA · [A6](Day%207/Assignment%206/README.md) Functions & Modularity · [A7](Day%207/Assignment%207/README.md) Terminal Execution | 3 coding notebooks + 7 MCQ reports |
| **Day 8** | [A1](Day%208/Assignment%201/README.md) K-Means MCQs · [A2](Day%208/Assignment%202/README.md) Unsupervised MCQs · [A3](Day%208/Assignment%203/README.md) K-Means Math · [A4](Day%208/Assignment%204/README.md) Bayes Learning · [A5](Day%208/Assignment%205/README.md) KNN MCQs · [A6](Day%208/Assignment%206/README.md) K-Means & LDA on Iris | `code/Assignment6_solu.ipynb` + 5 MCQ reports |
| **Day 9–11** | [A1](Day%209%20-%2011/Assignment%201/README.md) Foundational ML MCQs · [A2](Day%209%20-%2011/Assignment%202/README.md) Math & Equations MCQs · [A3](Day%209%20-%2011/Assignment%203/README.md) Customer Churn Classification · [A4](Day%209%20-%2011/Assignment%204/README.md) Scenario MCQs | 5-model churn benchmark (`data/`, `code/`) + 3 MCQ reports |
| **Day 12** | [A1 AdTech](Day%2012/Assignment%201/README.md) · [A2 Automotive](Day%2012/Assignment%202/README.md) · [A3 BFSI](Day%2012/Assignment%203/README.md) · [A4 Civil](Day%2012/Assignment%204/README.md) · [A5 Cybersecurity](Day%2012/Assignment%205/README.md) · [A6 EdTech](Day%2012/Assignment%206/README.md) · [A7 Energy](Day%2012/Assignment%207/README.md) · [A8 Healthcare](Day%2012/Assignment%208/README.md) · [A9 HR](Day%2012/Assignment%209/README.md) · [A10 IT Infra](Day%2012/Assignment%2010/README.md) · [A11 Supply Chain](Day%2012/Assignment%2011/README.md) · [A12 Telecom](Day%2012/Assignment%2012/README.md) · [A13 Linear Reg MCQs](Day%2012/Assignment%2013/README.md) · [A14 Logistic Reg MCQs](Day%2012/Assignment%2014/README.md) | 12 dual Logistic + Linear Regression pipelines (`data/`, `output/`) + 2 MCQ answer keys |
| **Day 13–14** | [A1 SVM Theory MCQs](Day%2013-14/Assignment%201/README.md) · [A2 SVM Industry MCQs](Day%2013-14/Assignment%202/README.md) · [A3 SVM Python & Industry Project](Day%2013-14/Assignment%203/README.md) | 12 SVM experiments + batch-aware defect detection + 2 MCQ reports |
| **Day 15** | [A1 HR Employee Attrition](Day%2015/Assignment%201/README.md) | `code/hr_employee_attrition_mlp.ipynb` (`MLPClassifier` vs baseline) |
| **Day 16** | [A1 Manufacturing Quality NN](Day%2016/Assignment%201/README.md) · [A2 Banking Loan Default NN](Day%2016/Assignment%202/README.md) · [A3 Neural Networks MCQs](Day%2016/Assignment%203/README.md) | 2 PyTorch tabular MLP pipelines (50k rows each, `output/` models & charts) + 60 NN MCQs |
| **Assignment-4** | [Anomaly Detection with MLflow](Assignment-4/README.md) | `code/anomaly_detection_mlflow.ipynb` (requires external Kaggle dataset & MLflow server) |
| **Course Assessments** | [Docker MCQ](Course%20Assessments/Docker%20MCQ/README.md) · [Kubernetes MCQ](Course%20Assessments/Kubernetes%20MCQ/README.md) · [MLflow MCQ](Course%20Assessments/MLflow%20MCQ/README.md) | 150 verified MLOps MCQs with technical explanations in `report/` |

---

## Technologies & Libraries

- **Language:** Python 3.12 (`.python-version`)
- **Core Data & Scientific Stack:** `numpy`, `pandas`, `scipy`, `openpyxl`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine Learning & Deep Learning:** `scikit-learn`, `torch` (PyTorch), `joblib`
- **Notebooks:** `jupyterlab`, `ipykernel`, `nbformat`, `nbclient`
- **Optional (Assignment-4):** `mlflow`, `xgboost`, `imbalanced-learn`

---

## Installation & Execution (UV)

1. Sync or create the virtual environment with `uv`:

```bash
uv sync
```

If using the full `requirements.txt` stack inside the virtual environment:

```bash
uv pip install -r requirements.txt
```

2. Launch JupyterLab from the repository root:

```bash
uv run jupyter lab
```

3. When executing any assignment notebook, run it with its working directory set to that assignment's `code/` folder so relative paths (`../data/...`, `../output/...`) resolve cleanly.

---

## Audit & Validation Report

See [REPOSITORY_AUDIT.md](REPOSITORY_AUDIT.md) for the complete repository comparison, file inventory, notebook validation results, and documented blockers.

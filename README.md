# Loan Default Prediction

This project explores historical Lending Club loan data and builds machine-learning classifiers to distinguish loans that were fully paid from those that were charged off. It includes notebooks for data cleaning, exploratory analysis, and model training and evaluation.

## Project Files

| File | Description |
| --- | --- |
| `Data_cleaning.ipynb` | Loads the raw Lending Club CSV, removes selected columns, and produces cleaned CSV files. |
| `Data_analysis.ipynb` | Explores loan status and applicant features, then trains and evaluates classification models, including a neural network. |

## Dataset

The dataset is not included in this repository. Download the Lending Club accepted-loan data from [Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club) and place `accepted_2007_to_2018Q4.csv` in the project root, alongside the notebooks.

The notebooks create `Up_LoanApproval.csv` and `Cleaned_LoanApproval.csv` in the project root. The analysis notebook reads `Cleaned_LoanApproval.csv`, so run the cleaning notebook first.

## Setup

Use Python 3 and install the notebook dependencies:

```bash
python -m pip install pandas numpy matplotlib seaborn skimpy scikit-learn tensorflow notebook
```

Start Jupyter from the project root:

```bash
jupyter notebook
```

Open and run `Data_cleaning.ipynb` from top to bottom. After it creates `Cleaned_LoanApproval.csv`, open and run `Data_analysis.ipynb`.

## Notes

- The raw dataset is large; loading and processing it can take time and requires sufficient memory.
- Results depend on the dataset version, preprocessing, and execution environment. Treat the notebooks as an educational analysis, not as a validated tool for making lending decisions.
- This repository is a personal copy of the [original project](https://github.com/Kridosz/Loan-Default-Prediction_Model). Review the original project's license and the dataset's terms before redistributing or reusing its contents.



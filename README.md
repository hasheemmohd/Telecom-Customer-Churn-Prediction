# Telecom Customer Churn Prediction

## Project Overview

This project compares explainable machine learning models for customer churn prediction in the telecommunications sector. It evaluates Logistic Regression, Random Forest and Gradient Boosting using predictive performance, probability calibration and explanation-stability analysis.

The project was developed as part of the MSc Information Technology with Data Analytics programme at the University of the West of Scotland.

## Dataset

The analysis uses the publicly available IBM Telco Customer Churn dataset.

- Records: 7,043
- Columns: 21
- Predictors: 19 (excluding customer ID and churn outcome)
- Target: customer churn (`Yes` / `No`)

The notebook downloads the source CSV when it is not present and verifies it against the SHA-256 fingerprint used in the analysis. The dataset itself is not included in this repository.

Dataset source: https://github.com/IBM/telco-customer-churn-on-icp4d

## Models and Evaluation

The analysis compares:

- Logistic Regression
- Random Forest
- Gradient Boosting

Evaluation includes ROC-AUC, average precision, precision, recall, F1-score, Brier score, bootstrap confidence intervals, calibration analysis and grouped SHAP-style feature attribution with repeated-fit stability checks.

The report and notebook contain the detailed methodology, results, figures and limitations.

## Repository Structure

- `Project_Report_Redacted.docx` – Project report with personal identifiers removed.
- `UK7003_Telecom_Churn_Analysis.ipynb` – Reproducible analysis notebook.
- `requirements.txt` – Python dependencies.
- `.gitignore` – Excludes local datasets, generated results and temporary files.

## Software Requirements

- Python 3.12
- Jupyter Notebook or JupyterLab
- Packages listed in `requirements.txt`

## Installation and Execution

1. Install Python 3.12.
2. Clone or download this repository.
3. Create and activate a virtual environment.
4. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Open the notebook:

   ```bash
   jupyter notebook UK7003_Telecom_Churn_Analysis.ipynb
   ```

6. Run the notebook cells from top to bottom. The notebook downloads and verifies the IBM CSV if it is not already available, then creates a `results/` directory for generated outputs.

## Data and Reproducibility

The IBM dataset is obtained separately at runtime and is not committed to this repository. Generated results and local data files are excluded by `.gitignore`. The notebook records the dataset fingerprint and analysis outputs to support reproducibility.

## Research Limitations

The project evaluates models using the specified public dataset and experimental split. Results should be interpreted within that dataset and study design. Predictive associations do not establish causation, and model explanations should not be treated as direct evidence of causal effects or as automatic customer-retention decisions.

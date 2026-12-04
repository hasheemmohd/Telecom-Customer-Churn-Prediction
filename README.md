# A Comparative Evaluation of Explainable Machine Learning Models for Customer Churn Prediction in the Telecommunications Sector

## Project overview

This project compares three machine-learning classifiers for telecommunications customer churn prediction:

- Logistic Regression
- Random Forest
- Gradient Boosting

As described in the UK7003 project report, the comparison considers ranking performance, classification performance at validation-selected thresholds, probability calibration, probability-scale SHAP explanations, and explanation stability across repeated model refits. The study is an internal comparison using the IBM Telco Customer Churn dataset; it does not establish prospective performance at another provider or the effect of retention interventions.

## Dataset

The study uses the publicly accessible IBM Telco Customer Churn dataset. The report records 7,043 customer records and 21 raw columns. After excluding the customer identifier and churn target, 19 predictors remain.

The report's data audit records 1,869 churned customers (26.54%), 11 missing `TotalCharges` values (all at zero tenure), no discarded rows, and no duplicate customer identifiers. The analysis uses stratified training, validation and test partitions:

| Partition | Records | Churned | Churn rate |
|---|---:|---:|---:|
| Training | 4,225 | 1,121 | 26.53% |
| Validation | 1,409 | 374 | 26.54% |
| Test | 1,409 | 374 | 26.54% |

The dataset is obtained from IBM's archived repository. The notebook checks the source file fingerprint before analysis; the dataset itself is not included in this repository.

Source: https://github.com/IBM/telco-customer-churn-on-icp4d

## Analysis described in the report

The report describes preprocessing fitted using training data, hyperparameter selection using training data, and classification-threshold selection using validation data. The final model comparison uses the held-out test partition.

Evaluation measures include ROC-AUC, average precision, precision, recall, F1-score, confusion matrices, Brier scores and calibration curves. Paired bootstrap intervals compare the ensemble models with Logistic Regression. Probability-scale SHAP explanations are estimated for 128 test records and three selected individual cases. Ten bootstrap refits per classifier are used to assess global feature-rank overlap, full-rank correlation and local contribution-direction agreement.

The report's detailed research design, results, discussion and limitations are in the Word document.

## Repository contents

- `Project_Report_Redacted_Final.docx` — report document with personal identifiers removed.
- `UK7003_Telecom_Churn_Analysis.ipynb` — analysis notebook.
- `requirements.txt` — Python packages required by the notebook.
- `.gitignore` — excludes the downloaded dataset, generated results and local environment files.

## Environment and installation

The report states that the software versions used for the run are recorded in `results/evaluation.json`. The exact version numbers are therefore written to that generated file when the notebook completes; they are not listed individually in the report text.

Create and activate a virtual environment, then install the notebook dependencies:

```bash
python -m venv .venv
# Windows PowerShell
.venv\\Scripts\\Activate.ps1
# macOS/Linux
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Open the notebook and run its cells in order:

```bash
jupyter notebook UK7003_Telecom_Churn_Analysis.ipynb
```

The notebook downloads and verifies the dataset if it is not already available, then writes the evaluation record, tables and figures to `results/`. Generated results are not included in the repository; they are created when the notebook is run.

## Limitations

The report treats the results as an internal comparison on this cross-sectional public dataset. They should not be interpreted as evidence of future performance at another telecommunications provider, causal explanations of churn, or the effectiveness of contacting customers with retention offers. The three local examples in the report were retained customers, which limits what those illustrations can show about churned customers.

## Generative AI disclosure

The report states: “The accompanying evaluation notebook and code, numerical outputs and figures were produced with generative AI assistance as part of this report revision. They should be credited in accordance with the applicable university disclosure requirements.” Follow the specific UK7003 assessment instructions and applicable University requirements when submitting or sharing this work.

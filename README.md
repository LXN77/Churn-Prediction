# Customer Churn Prediction

> 🚧 **Status: In Progress** — EDA complete. Modelling pipeline in progress.

A machine learning project on customer churn prediction using a dataset
of 64,374 customers with 12 features including usage behaviour, support history,
payment patterns, and subscription details.

---

## What's Done

### Exploratory Data Analysis (`01_eda.ipynb`)

- Dataset shape, dtypes, missing value check, duplicate check
- Target variable distribution — ~47% churn rate (balanced, no resampling needed)
- Numerical feature distributions split by churn label
- Mean comparison table: average churner vs non-churner
- Categorical feature churn rates (stacked bar charts)
- Correlation heatmap — identified `Support Calls` and `Payment Delay` as strongest signals
- Outlier check via boxplots and IQR — confirmed no removal needed

---

## What's Coming

- `02_modelling_and_audit.ipynb` — model building, bug audit (data leakage found and fixed), pipeline
- `03_hyperparameter_tuning.ipynb` — GridSearchCV, feature importance
- `src/` — modular Python code (preprocessor, trainer, evaluator)
- Docker + CI setup

---

## Project Structure

```
churn-prediction/
├── data/
│   └── churn_data.csv          # 64,374 rows, 12 columns
├── 01_eda.ipynb                # EDA notebook (complete)
└── requirements.txt
```

---

## Run Locally

```bash
# Clone the repo
git clone https://github.com/LXN77/Churn-Prediction.git
cd churn-prediction

# Install dependencies
pip install -r requirements.txt

# Launch notebook
jupyter notebook 01_eda.ipynb
```

---

## Key EDA Findings

| Feature | Correlation with Churn | Observation |
|---------|----------------------|-------------|
| Support Calls | ~0.49 | Churners call support significantly more |
| Payment Delay | ~0.42 | Churners delay payments more often |
| Total Spend | ~-0.15 | Non-churners spend slightly more |
| Age | ~0.01 | Weak predictor |

---

## Tech Stack

Python · pandas · numpy · matplotlib · seaborn · scikit-learn (coming)

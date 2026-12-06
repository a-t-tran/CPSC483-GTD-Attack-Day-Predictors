# CPSC 483 Attack Day Predictor

CPSC 483 (Fall 2026) group project: predicting high-risk days for terrorist attacks using the Global Terrorism Database (GTD).

**Question:** for each world region on each day, will at least one attack happen? And does the day of the week still matter once we know how many attacks the region has had recently?

## Team

| Member | Work |
|---|---|
| Aylani Tran | Gradient boosting, repo setup, model comparison, conclusion, slides |
| Luis Torres | Data loading and cleaning (notebook 01), SVM |
| Justin Cox | Preprocessing and train/test split (notebook 02), random forest |
| Julian Jimenez | Logistic regression |

## Setup

1. Install Python 3.12 and the packages:
   ```
   pip install -r requirements.txt
   ```
2. Download the dataset as described in [`data/README.md`](data/README.md) and put `globalterrorismdb_0718dist.csv` in `data/`. The data files are not in the repo because they are too large for GitHub.

## Running the notebooks

Run them in this order from the `notebooks/` folder. Each one reads the files the earlier ones save.

| Notebook | What it does | Saves |
|---|---|---|
| `01_data_loading_and_eda.ipynb` | Loads the raw file, drops the 891 incidents with unknown dates, counts attacks by weekday, and counts attacks per region per day | `data/region_day_counts.csv`, `reports/figures/attacks_by_weekday.png` |
| `02_preprocessing.ipynb` | Builds the full region × day table (12 regions × 17,167 days, 1993 removed), adds calendar and recent-activity features, and splits by time | `data/train.csv` (1970–2012), `data/test.csv` (2013–2017) |
| `03_logistic_regression.ipynb` | Logistic regression | figures in `reports/figures/` |
| `04_svm.ipynb` | Linear SVM | `reports/figures/svm_*.png` |
| `05_gradient_boosting.ipynb` | Gradient boosting | `reports/figures/gb_*.png` |
| `06_random_forest.ipynb` | Random forest | `reports/figures/rf_*.png` |

Each model notebook tunes hyperparameters with time-ordered cross-validation (`TimeSeriesSplit`) on the training years, scores the tuned model once on 2013–2017 (accuracy, precision, recall, F1, ROC-AUC), and retrains it without the calendar features to test whether the day matters.

## Features

19 features per region-day:

- **Calendar (4):** day of week, month, day of month, weekend flag
- **Recent activity (3):** attacks in the region yesterday, in the past 7 days, and in the past 30 days (past days only, so the day being predicted is never included)
- **Region (12):** one-hot encoded

## Repo layout

```
data/              dataset goes here (not tracked)
notebooks/         the notebooks above
reports/figures/   charts saved by the notebooks
requirements.txt   Python packages
```

## Data source

National Consortium for the Study of Terrorism and Responses to Terrorism (START), University of Maryland. Global Terrorism Database, via Kaggle: https://www.kaggle.com/datasets/START-UMD/gtd

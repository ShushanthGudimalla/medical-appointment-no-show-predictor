# Medical Appointment No-Show Predictor

ITEC 3040 final project for predicting whether a patient is likely to miss a scheduled medical appointment.

The project uses the Kaggle medical appointment no-show dataset, cleans appointment and patient features, trains classification models, and exposes predictions through a Streamlit app.

## Features

- Cleans appointment records and removes invalid ages or negative waiting days.
- Creates a `WaitingDays` feature from scheduled and appointment dates.
- Trains Logistic Regression, Decision Tree, and Random Forest classifiers.
- Saves reusable model artifacts for the Streamlit UI.
- Lets users enter patient and appointment details to estimate no-show probability.
- Includes exploratory plots for age distribution, no-show counts, SMS reminders, waiting days, and feature importance.

## Tech Stack

- Python
- pandas
- NumPy
- scikit-learn
- matplotlib
- seaborn
- Streamlit

## Project Files

```text
.
├── app.py                         # Streamlit prediction UI
├── analysis.py                    # Data cleaning, EDA, training, evaluation
├── KaggleV2-May-2016.csv          # Dataset
├── requirements.txt               # Python dependencies
├── scaler.pkl                     # Saved scaler
├── feature_columns.pkl            # Saved feature order
├── models/
│   ├── best_model.pkl             # Logistic Regression model used by the UI
│   └── model_dt.pkl               # Decision Tree model
├── docs/
│   └── project-proposal-summary.md
└── plot_*.png                     # EDA and feature-importance visuals
```

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Streamlit app:

```bash
streamlit run app.py
```

Retrain models and regenerate plots:

```bash
python analysis.py
```

## Note About Model Artifacts

The trained Random Forest artifact is intentionally excluded from GitHub because it is too large for normal repository storage. Running `analysis.py` locally will regenerate `models/model_rf.pkl`.

The Streamlit app automatically loads the model artifacts that are present, so the public repository still runs with the included Logistic Regression and Decision Tree models.


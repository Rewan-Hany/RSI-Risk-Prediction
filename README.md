# Programmer RSI Risk Prediction

A Flask web app that takes a programmer's daily work habits and returns an RSI
(repetitive strain injury) risk estimate from a trained scikit-learn model.

**Live:** https://rsi-risk-prediction-public.vercel.app/

## What it does

- One form for the habits that drive strain: daily sitting hours, breaks per
  day, years of programming, sleep hours, age, typing hours per day, current
  pain level, sitting posture, stretching, keyboard type, device type and job
  role.
- The result shows the risk level and score, the confidence, the body areas most
  affected, the top risk factors behind the score and the recommendations that
  follow from them.
- Every prediction is kept in the browser's local storage (the last 20) and
  drawn as a risk trend, so nothing is stored on a server.
- "Export Report" downloads the current result and its inputs as a text report.

## How the model works

- The model served by the app is a full scikit-learn `Pipeline` — imputation,
  scaling and logistic regression — saved with joblib. The page posts the raw
  answers to `/predict` and gets back the probability of high risk.
- `RSI_Model.ipynb` holds the analysis: missing-value and duplicate handling,
  encoding, the preprocessing pipeline, a comparison of logistic regression
  against k-NN, SVM, decision tree and ensemble models, hyperparameter tuning,
  repeated cross-validation, ROC/AUC and feature importance.

## Low / Medium / High

The deployed model is binary: it was trained to output Low or High. The three
levels in the interface come from bucketing `P(High)` on the client:

```
P(High) < 35%         -> Low
35% <= P(High) < 65%  -> Medium
P(High) >= 65%        -> High
```

That is a confidence zone around the model's decision boundary, not a separately
trained Medium class, and the page says so under every result. The notebook also
trains a true three-class pipeline; the binary model is the one that is deployed.

## Project structure

```
app.py                            Flask backend and /predict endpoint
tuned_lr_rsi_risk_model.joblib    model bundle the app loads
best_rsi_risk_model.joblib        best multi-class model from the notebook
templates/index.html              the form and result page
static/style.css                  styles
static/script.js                  prediction call, history, trend, export
RSI_Model.ipynb                   EDA, training, tuning, evaluation
RSI_Project_Presentation.pptx     project presentation
requirements.txt
vercel.json                       deployment config
```

## Run locally

```bash
python -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000

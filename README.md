# Credit_Card_Fraud_Detection
End-to-end machine learning pipeline for detecting fraudulent credit card transactions on a severely imbalanced dataset (0.27% fraud rate), built with XGBoost, evaluated with threshold-aware metrics, and tracked with MLflow.

Highlights


Built an end-to-end ML pipeline on 59,511 transactions (162 fraud cases, 0.27% fraud rate); achieved 93.75% precision and 91.84% recall on the fraud class using XGBoost with cost-sensitive learning (scale_pos_weight).
Benchmarked K-Nearest Neighbors against baseline and hyperparameter-tuned XGBoost (GridSearchCV / RandomizedSearchCV), validated with 5-fold stratified cross-validation achieving a mean PR-AUC of 0.91 (± 0.035).
Addressed class imbalance two ways — cost-sensitive learning (scale_pos_weight) and SMOTE oversampling on the training set only — and compared both on the untouched test set.
Selected a deliberate decision threshold (0.9478) chosen to guarantee ≥90% recall while maximizing precision at that recall, rather than defaulting to 0.5.
Tracked every experiment (baseline, tuned, SMOTE) with MLflow — parameters, metrics, and model artifacts — for a reproducible, comparable run history.
Persisted the final model (joblib) alongside a metadata file (feature order, threshold, metrics) for downstream deployment.


Dataset


59,511 transactions, 162 labeled as fraud (0.27% fraud rate) — a highly imbalanced binary classification problem.
30 features: Time, Amount, and V1–V28 (PCA-anonymized transaction features from the original Kaggle Credit Card Fraud dataset).
No missing values apart from a handful of nulls in V16–V24, handled during preprocessing.


Approach


EDA — class balance, transaction amount distributions (legit vs. fraud), time-based patterns, feature correlation heatmap.
Train/test split — 70/30 stratified split to preserve the fraud/legit ratio in both sets.
Baseline models — K-Nearest Neighbors and untuned XGBoost, evaluated via confusion matrix.
Cost-sensitive learning — XGBoost with scale_pos_weight set to the class ratio, so the loss function penalizes missed fraud more heavily without altering the training data.
Hyperparameter tuning — GridSearchCV and RandomizedSearchCV over max_depth and learning_rate.
Rigorous evaluation — full classification report, PR-AUC (the right metric for a ~0.3% positive class, where ROC-AUC can be misleadingly optimistic), and 5-fold stratified cross-validation to sanity-check that performance isn't an artifact of one split.
Threshold selection — computed the full precision-recall curve and picked the threshold that guarantees ≥90% recall at the best available precision, instead of the default 0.5 cutoff.
SMOTE comparison — resampled only the training set with SMOTE, retrained, and compared PR-AUC against the scale_pos_weight approach on the same held-out test set to avoid data leakage.
Experiment tracking — every model run (baseline, tuned, SMOTE) logged to MLflow with its hyperparameters, metrics, and serialized model artifact.
Model persistence — final model saved with joblib, alongside a JSON metadata file capturing the feature order, chosen threshold, and headline metrics for reproducible deployment.


Results

ModelPrecision (Fraud)Recall (Fraud)PR-AUCKNN (baseline)——— (see confusion matrix in notebook)XGBoost (baseline, no weighting)——logged via MLflowXGBoost + scale_pos_weight (tuned, final)93.75%91.84%0.9266 (single split) / 0.9100 ± 0.035 (5-fold CV)XGBoost + SMOTElogged via MLflowlogged via MLflowlogged via MLflow

Final model: XGBoost, learning_rate=0.2, max_depth=5, scale_pos_weight = class ratio, decision threshold = 0.9478.


Run the notebook end-to-end and open mlflow ui to see the full run-by-run comparison, including the SMOTE vs. scale_pos_weight head-to-head.



Tech Stack

Python · Pandas · Scikit-learn · XGBoost · imbalanced-learn (SMOTE) · MLflow · Seaborn / Matplotlib

Project Structure

├── Credit_Card_Detection.ipynb   # full pipeline: EDA -> modeling -> tuning -> tracking -> persistence
├── fraud_model.joblib            # serialized final model
├── model_metadata.json           # feature order, threshold, metrics
├── mlruns/                       # MLflow experiment tracking data (generated on run)
└── README.md

How to Run

bashpip install pandas scikit-learn xgboost imbalanced-learn mlflow seaborn matplotlib
jupyter notebook Credit_Card_Detection.ipynb

To view experiment tracking after running the notebook:

bashmlflow ui
# open http://127.0.0.1:5000

Limitations & Future Work


Dataset is a 59,511-row subsample; results should be re-validated on the full ~285K-row Kaggle dataset before drawing production conclusions.
Features are the original PCA-anonymized columns — no manual feature engineering (e.g. transaction velocity, rolling aggregates, merchant-level encoding) has been added yet.
No model interpretability layer (e.g. SHAP) yet — would help explain individual fraud flags to a fraud analyst.
No deployment/serving layer yet (e.g. FastAPI endpoint around the persisted model).
mlruns/ is local by default; for team use, point mlflow.set_tracking_uri() at a shared/remote tracking server.

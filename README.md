<div align="center">

<!-- Animated Typing Header -->
<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=32&pause=1000&color=00D9FF&center=true&vCenter=true&multiline=true&width=900&height=100&lines=%F0%9F%92%B3+Credit+Card+Fraud+Detection;XGBoost+%2B+SMOTE+%2B+MLflow+Pipeline" alt="Typing SVG" /></a>

<br/>

<!-- Animated Wave Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1a1b27,100:00d9ff&height=200&section=header&text=Fraud%20Detection%20Pipeline&fontSize=45&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=End-to-end%20imbalanced%20classification%20with%20cost-sensitive%20learning%20%26%20experiment%20tracking&descSize=16&descAlignY=55&descColor=58a6ff" width="100%"/>

<br/>

<!-- Badges Row 1 - Status (replace yourusername/credit-card-fraud-detection with your actual repo path) -->
![GitHub last commit](https://img.shields.io/github/last-commit/yourusername/credit-card-fraud-detection?style=for-the-badge&color=00d9ff&labelColor=0d1117)
![GitHub repo size](https://img.shields.io/github/repo-size/yourusername/credit-card-fraud-detection?style=for-the-badge&color=7c3aed&labelColor=0d1117)
![GitHub stars](https://img.shields.io/github/stars/yourusername/credit-card-fraud-detection?style=for-the-badge&color=fbbf24&labelColor=0d1117)
![GitHub forks](https://img.shields.io/github/forks/yourusername/credit-card-fraud-detection?style=for-the-badge&color=34d399&labelColor=0d1117)

<br/>

<!-- Badges Row 2 - Tech Stack -->
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-006ACC?style=for-the-badge&logo=xgboost&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![imbalanced-learn](https://img.shields.io/badge/imbalanced--learn-SMOTE-red?style=for-the-badge)

<br/>

<!-- Badges Row 3 - Tools -->
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

<br/><br/>

<!-- Profile Views Counter -->
![Repo Views](https://komarev.com/ghpvc/?username=yourusername-fraud-detection&label=Repository+Views&color=00d9ff&style=for-the-badge)

</div>

---

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🧠 About This Project

> *An end-to-end machine learning pipeline for detecting fraudulent credit card transactions in a severely imbalanced dataset (0.27% fraud rate) — from EDA through cost-sensitive modeling, threshold-aware evaluation, and reproducible experiment tracking.*

Most fraud in the wild is rare, which makes accuracy a useless metric and naive classifiers dangerously misleading. This project is built around that reality: PR-AUC over ROC-AUC, stratified cross-validation over a single lucky split, a deliberately chosen decision threshold instead of the default 0.5, and two independent imbalance-handling strategies compared head-to-head rather than assumed.

### 🌟 Core Highlights
* **Cost-sensitive learning vs. SMOTE**: `scale_pos_weight`-tuned XGBoost benchmarked directly against SMOTE-resampled training data, on the same untouched test set.
* **Threshold-aware evaluation**: decision threshold chosen from the full precision-recall curve to guarantee ≥90% recall at the best available precision — not the default 0.5 cutoff.
* **Stratified 5-fold cross-validation**: confirms the headline PR-AUC (0.91 ± 0.035) isn't an artifact of one train/test split.
* **Full experiment tracking**: every model run (baseline, tuned, SMOTE) logged to MLflow with parameters, metrics, and the serialized model artifact.
* **Deployment-ready persistence**: final model saved via `joblib` alongside a JSON metadata file (feature order, threshold, metrics) for downstream serving.

---

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🗂️ Repository Structure

```
📦 credit-card-fraud-detection
│
├── 📓 Credit_Card_Detection.ipynb     # full pipeline: EDA -> modeling -> tuning -> tracking -> persistence
├── 🧠 fraud_model.joblib              # serialized final model
├── 📄 model_metadata.json             # feature order, threshold, metrics
├── 📊 mlruns/                         # MLflow experiment tracking data (generated on run)
└── 📘 README.md
```

---

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 📊 Dataset

| Property | Value |
| :--- | :--- |
| Transactions | 59,511 |
| Fraud cases | 162 (0.27%) |
| Features | 30 — `Time`, `Amount`, `V1`–`V28` (PCA-anonymized) |
| Missing values | Minimal, handled during preprocessing |
| Split | 70/30 stratified train/test |

---

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 📈 Results

| Model | Precision (Fraud) | Recall (Fraud) | PR-AUC |
| :--- | :---: | :---: | :---: |
| KNN (baseline) | — | — | logged via MLflow |
| XGBoost (baseline, no weighting) | — | — | logged via MLflow |
| **XGBoost + `scale_pos_weight` (tuned, final)** | **93.75%** | **91.84%** | 0.9266 (single split) / 0.9100 ± 0.035 (5-fold CV) |
| XGBoost + SMOTE | logged via MLflow | logged via MLflow | logged via MLflow |

**Final model:** XGBoost, `learning_rate=0.2`, `max_depth=5`, `scale_pos_weight` = class ratio, decision threshold = `0.9478`.

> Run the notebook end-to-end and launch `mlflow ui` to see the full run-by-run comparison, including SMOTE vs. `scale_pos_weight`.

---

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🗺️ Pipeline Roadmap

```mermaid
graph TD
    A[📊 EDA] --> B[✂️ Stratified Train/Test Split]
    B --> C[🤖 Baseline Models]
    C --> C1[KNN]
    C --> C2[XGBoost - untuned]

    B --> D[⚖️ Imbalance Handling]
    D --> D1[scale_pos_weight]
    D --> D2[SMOTE Oversampling]

    D1 --> E[🎛️ Hyperparameter Tuning]
    E --> E1[GridSearchCV]
    E --> E2[RandomizedSearchCV]

    E --> F[🎯 Threshold Selection]
    F --> G[✅ Stratified 5-Fold CV]

    D1 --> H[📡 MLflow Tracking]
    D2 --> H
    C --> H

    G --> I[💾 Model Persistence]
    H --> I

    style A fill:#0d1117,stroke:#00d9ff,color:#ffffff
    style D fill:#0d1117,stroke:#7c3aed,color:#ffffff
    style H fill:#0d1117,stroke:#34d399,color:#ffffff
    style I fill:#0d1117,stroke:#fbbf24,color:#ffffff
```

---

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🚀 How to Run

```bash
pip install pandas scikit-learn xgboost imbalanced-learn mlflow seaborn matplotlib
jupyter notebook Credit_Card_Detection.ipynb
```

To view experiment tracking after running the notebook:

```bash
mlflow ui
# open http://127.0.0.1:5000
```

---

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🔭 Limitations & Future Work

* Dataset is a 59,511-row subsample — results should be re-validated on the full ~285K-row Kaggle dataset before drawing production conclusions.
* No manual feature engineering yet (e.g. transaction velocity, rolling aggregates, merchant-level encoding).
* No model interpretability layer (e.g. SHAP) — would help explain individual fraud flags to a fraud analyst.
* No deployment/serving layer yet (e.g. a FastAPI endpoint around the persisted model).
* `mlruns/` is local by default — for team use, point `mlflow.set_tracking_uri()` at a shared/remote tracking server.

---

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🤝 Contributing

Suggestions and improvements are welcome — feel free to open an issue or pull request.

1. 🍴 Fork the project
2. 🌿 Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. 💾 Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. 📤 Push to the branch (`git push origin feature/AmazingFeature`)
5. 🔃 Open a pull request

---

<div align="center">

<!-- Animated Footer Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1a1b27,100:00d9ff&height=120&section=footer" width="100%"/>

<br/>

<b>Built by <a href="https://github.com/yourusername">Tarun</a></b>

<br/><br/>

<img src="https://forthebadge.com/images/badges/built-with-love.svg" />
<img src="https://forthebadge.com/images/badges/made-with-python.svg" />

</div>

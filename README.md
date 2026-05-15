<div align="center">

# 📉 Customer Churn Predictor

**Binary Classification Pipeline** — Logistic Regression vs Random Forest with ROC curves, confusion matrices & business ROI reporting

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![License](https://img.shields.io/badge/License-MIT-8BC34A?style=flat)](LICENSE)

</div>

---

## 🎯 What This Does

End-to-end churn prediction on synthetic Telco data (mirrors real Kaggle dataset). Covers the full pipeline clients actually pay for:

| Step | What | Tool |
|------|------|------|
| 📥 **Load** | 7K rows, 19 features | `pandas` |
| 🔍 **EDA** | Tenure vs churn, charge distributions | `seaborn` |
| ⚙️ **Prep** | Binary encode, one-hot, stratified split | `sklearn` |
| 🔧 **Engineer** | `is_new`, `is_long`, `charge_ratio` | custom |
| 📐 **Scale** | StandardScaler for LR | `sklearn` |
| 🤖 **Train** | LR + RF (both `class_weight="balanced"`) | `sklearn` |
| 📊 **Evaluate** | Classification report, ROC-AUC, confusion matrix | `sklearn` |
| 💰 **Business** | Revenue saved, campaign cost, ROI | custom |

> *The #1 freelance data science request. Clients always ask: "Who's leaving and how much will it cost us?"*

---

## 🚀 Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/churn-predictor.git
cd churn-predictor
pip install -r requirements.txt
jupyter notebook churn.ipynb
```

Runtime: **~30 seconds**

---

## 📊 Dataset

| Property | Value |
|----------|-------|
| **Samples** | 7,032 |
| **Features** | 19 original + 3 engineered = **22** |
| **Target** | Churn (`0 = No`, `1 = Yes`) |
| **Churn Rate** | ~27% |

### Key Features
- `tenure` — months as customer
- `MonthlyCharges` / `TotalCharges` — billing
- `Contract` — Month-to-month / One year / Two year
- `InternetService` — DSL / Fiber optic / No
- `TechSupport`, `OnlineSecurity` — add-ons
- `PaymentMethod` — Electronic check, Credit card, etc.

### 🔧 Engineered
| Feature | Logic |
|---------|-------|
| `is_new` | `tenure <= 6` — high-risk onboarding |
| `is_long` | `tenure >= 48` — loyalty flag |
| `charge_ratio` | `Monthly / Total` — spend acceleration |

---

## 📈 Results

| Metric | 📊 Logistic Regression | 🌲 Random Forest |
|--------|------------------------|------------------|
| **Accuracy** | ~78% | ~80% |
| **Precision (Churn)** | ~65% | ~68% |
| **Recall (Churn)** | ~75% | ~72% |
| **F1 (Churn)** | ~70% | ~70% |
| **ROC-AUC** | ~0.83 | ~0.85 |

**Winner: Random Forest** — slightly better AUC and precision.

---

## 🖼️ Screenshots

### EDA Overview
Tenure and monthly charges by churn status.

![EDA](outputs/eda.png)

### Confusion Matrices
Side-by-side LR vs RF prediction accuracy.

![Confusion](outputs/confusion.png)

### ROC Curves
Model discrimination power. Higher curve = better.

![ROC](outputs/roc.png)

### Feature Importance
Top 15 drivers of churn from Random Forest.

![Importance](outputs/importance.png)

---

## 💰 Business Impact

Assumptions:
- Avg monthly charge: **~$65**
- Retention offer cost: **$50 per customer**
- Horizon: **1 year**

| | 📊 Logistic Regression | 🌲 Random Forest |
|---|:---:|:---:|
| Targeted customers | ~480 | ~460 |
| Correctly caught | ~310 | ~315 |
| Revenue saved/yr | **$242K** | **$246K** |
| Campaign cost | **$24K** | **$23K** |
| **Net benefit/yr** | **$218K** | **$223K** |
| **ROI** | **9.1x** | **9.7x** |

> **Bottom line:** Every $1 spent on retention returns ~$10 in saved revenue. Model pays for itself in the first month.

---

## 📁 Project Structure

```
churn-predictor/
├── 📓 churn.ipynb              # Main notebook
├── 📄 README.md                # This file
├── 📄 requirements.txt         # Dependencies
├── 🚫 .gitignore
└── 📂 outputs/                 # Generated artifacts
    ├── eda.png
    ├── confusion.png
    ├── roc.png
    ├── importance.png
    ├── lr.pkl                  # Serialized LR model
    ├── rf.pkl                  # Serialized RF model
    └── scaler.pkl              # Serialized scaler
```

---

## 🛠️ Tech Stack

<div align="center">

| Category | Tools |
|----------|-------|
| **Language** | Python 3.10+ |
| **ML** | scikit-learn |
| **Data** | pandas, numpy |
| **Viz** | matplotlib, seaborn |
| **Serialize** | joblib |
| **Env** | Jupyter Notebook |

</div>

---

## 🔮 Future Work

- [ ] Hyperparameter tuning (`GridSearchCV` / `Optuna`)
- [ ] XGBoost / LightGBM comparison
- [ ] SMOTE for class imbalance
- [ ] Threshold tuning (precision vs recall trade-off)
- [ ] FastAPI deployment
- [ ] Streamlit dashboard for stakeholders

---

<div align="center">

**⭐ Star this repo if you found it useful!**

Built for the freelance client who asks: *"Can you predict who's leaving and how much it'll cost us?"*

</div>

# 🏦 Monsoon Credit Default Prediction — Bureau Data Modelling

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/LightGBM-Ensemble-F7931E?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/CatBoost-Ensemble-FFC107?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/SHAP-Explainability-8A2BE2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/ROC--AUC-0.6471-brightgreen?style=for-the-badge"/>
</p>

<p align="center">
  <b>A production-grade, end-to-end credit default prediction pipeline powered by a blended LightGBM + CatBoost ensemble, bureau-grounded feature engineering, a full diagnostic evaluation suite, and RBI-aligned SHAP model explainability.</b>
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Model Performance](#-model-performance)
- [Project Structure](#-project-structure)
- [Notebook Architecture](#-notebook-architecture)
- [Feature Engineering](#-feature-engineering)
- [Tech Stack](#-tech-stack)
- [Quick Start (Local)](#-quick-start-local)
- [Results & Business Insights](#-results--business-insights)

---

## 🔍 Overview

This project solves a **binary credit default classification problem** using real-world bureau data — accounts history, credit enquiry logs, and target default flags. The pipeline is built to mirror the end-to-end workflow of a professional credit risk team:

- Raw bureau JSON/CSV files are ingested, parsed, and merged into a single master table.
- 25+ domain-specific features are hand-crafted across four credit risk pillars: **Capacity, Character, History, and Mix**.
- Three models (Logistic Regression, LightGBM, CatBoost) are trained under **5-Fold Stratified Cross-Validation** and blended via interactive weight sliders.
- A full diagnostic evaluation suite covers ROC, PR, KS, Gini, Lift, Confusion Matrix, and Calibration.
- Individual predictions are explained using **SHAP Waterfall charts**, enabling transparent, auditable credit decisions aligned with **RBI Fair Lending guidelines** and **SR 11-7** supervisory standards.

---

## 📊 Model Performance

| Metric | Value | Industry Benchmark | Status |
|---|---|---|---|
| **ROC-AUC** | **0.6471** | > 0.60 = stable risk signal | ✅ Production Viable |
| **Gini Coefficient** | **0.2942** | > 0.25 = acceptable risk gradient | ✅ Validated |
| **KS Statistic** | **0.2124** | > 0.20 = standard retail separation | ✅ Validated |
| **Average Precision** | **0.1475** | ~2× lift over random baseline (0.081) | ✅ Operational Lift |
| **Fold AUC Std Dev** | **< 0.005** | < 0.01 = highly stable splits | ✅ Robust / No Leakage |

> Reviewing the **top 20% of highest-risk applicants** captures **36% of all defaults** — a **1.80× lift** over a random unmodelled process.

---

## 📁 Project Structure

```
monsoon-credit-default/
│
├── data/
│   ├── train/
│   │   ├── accounts_data_train.json
│   │   ├── enquiry_data_train.json
│   │   └── train_flag.csv
│   └── test/
│       ├── accounts_data_test.json
│       ├── enquiry_data_test.json
│       └── test_flag.csv
│
├── monsoon_credit_default_FINAL.ipynb   # Main notebook (all sections)
├── final_submission.csv                  # Model output predictions
│
├── Dockerfile
├── requirements.txt
├── .dockerignore
├── .gitignore
└── README.md
```

---

## 📓 Notebook Architecture

| Section | Content |
|---|---|
| **0 — Setup** | Imports, reproducibility seed, plot aesthetics |
| **1 — Data Ingestion** | Train + Test master table generation from JSON + CSV |
| **2 — EDA** | 6 core portfolio charts: class imbalance, DPD buckets, credit types, enquiry trends |
| **3 — Feature Engineering** | 25+ bureau features across Capacity, Character, History, Mix pillars |
| **4 — Modelling** | Blended Ensemble (LR + LightGBM + CatBoost) · 5-Fold Stratified CV |
| **5 — Evaluation** | ROC, PR, KS, Gini, Lift, Confusion Matrix, Threshold Analysis |
| **6 — Interpretability** | Global SHAP Beeswarm + Local SHAP Waterfall (RBI-compliant adverse action) |
| **7 — Submission** | End-to-end pipeline prediction generation |
| **8 — Summary** | Performance benchmarks, feature pillar summary, next steps |

---

## ⚙️ Feature Engineering

Features are engineered from the ground up across four credit risk pillars:

| Pillar | Key Features | Business Logic |
|---|---|---|
| **Capacity** | `total_loan_amt`, `n_open_loans`, `pct_open_loans` | Total debt exposure and open loan ratio — measures over-leverage |
| **Character** | `worst_dpd`, `total_dpd_90s`, `avg_dpd_trend`, `last_dpd` | Delinquency depth, recency, and trajectory from payment history strings |
| **History** | `avg_loan_age`, `max_loan_age`, `n_credit_types` | Length and breadth of credit usage over time |
| **Mix** | `has_secured_credit`, `has_revolving_loan`, `n_enquiry_types` | Credit product diversity; secured borrowers carry structurally lower default risk |
| **Enquiry** | `n_enq_last_30d`, `n_enq_last_90d`, `days_since_last_enq` | Short-burst enquiry spikes signal immediate financial distress |
| **Thin File** | `is_thin_file_acc`, `is_thin_file_enq` | Flags applicants with no bureau history for separate treatment |

All features are engineered separately on train and test using a **leakage-free reference date** to prevent future data contamination.

---

## 🛠 Tech Stack

| Layer | Libraries |
|---|---|
| **Data** | `pandas`, `numpy`, `itertools` |
| **Models** | `lightgbm`, `catboost`, `scikit-learn` |
| **Evaluation** | `scipy`, `sklearn.metrics`, `sklearn.calibration` |
| **Interpretability** | `shap` |
| **Visualization** | `matplotlib`, `seaborn` |
| **Interactive UI** | `ipywidgets` |
| **Infra** | `Docker`, `Git` |

---

## 🚀 Quick Start (Local)

### Prerequisites

- Python 3.10+
- pip

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/CodeWithSrish/finrisk-ml.git
cd monsoon-credit-default

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate          # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Add your data files
# Place the data/ folder (see Project Structure above) at the repo root.

# 5. Launch the notebook
jupyter notebook monsoon_credit_default_FINAL.ipynb
```

---

## 💡 Results & Business Insights

**Top 20% Lift:** Reviewing only the top 20% highest-risk applicants flags **36% of all defaults** — a **1.80× lift** over random review, enabling risk teams to protect the portfolio while fast-tracking the remaining 80% of healthy applications.

**KS Threshold @ 0.95:** The maximum separation between good and bad borrowers peaks at a model score of **0.95**, giving the credit policy team a clean, mathematically-grounded cutoff for automated underwriting rules.

**70% Approval Rate Simulation:** Running the confusion matrix at a 70th-percentile cutoff yields a visible breakdown of true negatives (approved good loans), false positives (rejected good loans), false negatives (missed NPAs), and true positives (caught NPAs) — enabling data-driven cutoff calibration.

**SHAP Adverse Action Letters:** The local SHAP waterfall for the highest-risk applicant shows `total_overdue_amt` (+0.65) and `max_overdue_amt` (+0.34) as primary rejection drivers — enabling RBI-compliant, applicant-level credit decision letters.

---

## 📄 License

This project is licensed under the MIT License.

---

<p align="center">Built with ❤️ for the Indian retail credit ecosystem</p>

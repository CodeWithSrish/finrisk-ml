# 🏦 FinRisk ML — Credit Default Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/LightGBM-Ensemble-F7931E?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/CatBoost-Ensemble-FFC107?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/SHAP-Explainability-8A2BE2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
</p>

<p align="center">
<b>End-to-End Credit Default Prediction Pipeline built using bureau data, feature engineering, ensemble machine learning, explainable AI, and Dockerized reproducibility.</b>
</p>

---

## 🌟 Project Highlights

✅ Credit Risk Modelling using Bureau Data

✅ 25+ Domain-Driven Risk Features

✅ Logistic Regression Baseline

✅ LightGBM & CatBoost Benchmarking

✅ Ensemble Learning Approach

✅ SHAP Explainability

✅ Dockerized Environment

✅ Interactive HTML Report Included

✅ End-to-End Prediction Pipeline

---

## 📊 Model Performance

| Metric | Score |
|----------|----------|
| ROC-AUC | 0.6471 |
| Gini Coefficient | 0.2942 |
| KS Statistic | 0.2124 |
| Average Precision | 0.1475 |

### Business Insights

- Top 20% highest-risk applicants capture approximately 36% of defaults.
- Strong improvement over random review strategy.
- Supports data-driven underwriting decisions.
- Explainable predictions through SHAP analysis.

---

## 📁 Repository Structure

```text
finrisk-ml/
│
├── data/
│
├── notebooks/
│   ├── FinRisk.ipynb
│   └── FinRisk.html
│
├── final_submission_srishti_rajput.csv
│
├── Dockerfile
├── .dockerignore
├── .gitignore
├── requirements.txt
├── README.md
```

---

## 🔬 Feature Engineering

Features were engineered across major credit risk pillars:

### Capacity
- Total loan amount
- Number of active loans
- Open loan percentage

### Character
- Worst DPD
- Total DPD 90+
- Delinquency trends
- Recent payment behaviour

### Credit History
- Average loan age
- Maximum loan age
- Number of credit types

### Credit Mix
- Secured credit indicator
- Revolving credit indicator

### Enquiry Behaviour
- Recent enquiries (30/90 days)
- Days since last enquiry

### Thin File Detection
- Limited credit history indicators

All features were generated using leakage-free logic to mimic real-world underwriting workflows.

---

## 🤖 Models Evaluated

### Logistic Regression
Used as a baseline model for comparison.

### LightGBM
Gradient boosting model optimized for tabular credit risk data.

### CatBoost
Boosting model capable of handling complex feature interactions.

### Final Ensemble
Weighted combination of model predictions to maximize validation performance.

---

## 📈 Evaluation Metrics

The following metrics were used to evaluate model performance:

- ROC-AUC
- Precision-Recall Curve
- Gini Coefficient
- KS Statistic
- Lift Analysis
- Confusion Matrix
- Threshold Analysis

---

## 🔍 Model Explainability

SHAP (SHapley Additive exPlanations) was used to provide:

### Global Explanations
- Feature importance ranking
- Driver analysis

### Local Explanations
- Individual prediction reasoning
- Waterfall plots
- Risk factor breakdown

This improves transparency and trust in model decisions.

---

## 📑 Interactive HTML Report

If GitHub notebook rendering is unavailable, a fully rendered notebook version is included:

```text
notebooks/FinRisk.html
```

The report contains:

- Complete analysis
- Visualizations
- Feature engineering walkthrough
- Model evaluation
- SHAP explainability
- Final results

---

## 🐳 Docker Support

This project is fully containerized.

### Build Docker Image

```bash
docker build -t finrisk-ml .
```

### Run JupyterLab

```bash
docker run -p 8888:8888 finrisk-ml
```

Open:

```text
http://localhost:8888/lab
```

This launches the notebook environment with all dependencies pre-installed.

---

## 🚀 Quick Start

### Clone Repository

```bash
git clone https://github.com/CodeWithSrish/finrisk-ml.git
cd finrisk-ml
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/FinRisk.ipynb
```

---

## 🛠 Tech Stack

### Programming
- Python

### Data Processing
- Pandas
- NumPy

### Machine Learning
- Scikit-Learn
- LightGBM
- CatBoost

### Explainability
- SHAP

### Visualization
- Matplotlib
- Seaborn

### Infrastructure
- Docker
- Git
- GitHub

---

## 🎯 Skills Demonstrated

- Machine Learning
- Credit Risk Analytics
- Feature Engineering
- Ensemble Learning
- Model Evaluation
- Explainable AI
- SHAP
- Cross Validation
- Python
- Pandas
- Scikit-Learn
- LightGBM
- CatBoost
- Docker
- Git & GitHub

---

## 👩‍💻 Author

**Srishti Rajput**

Machine Learning | Data Science | Risk Analytics

---

⭐ If you found this project useful, consider giving it a star.

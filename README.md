# Predictive Analytics – England Men's T20 International Cricket Dataset

Supervised learning project using Python to analyse historical England Men's T20 International cricket data and forecast match performance outcomes.

---

## Overview

This project applies predictive modelling techniques to structured cricket performance data. The goal was to identify the key variables influencing match outcomes and build a model capable of forecasting performance indicators from historical data.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core development language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computation and feature engineering |
| Scikit-learn | Machine learning models (regression, classification) |
| Matplotlib / Seaborn | Data visualisation and reporting |

---

## Project Workflow

### 1. Data Collection & Pre-processing
- Sourced structured historical T20 match data
- Conducted thorough data cleaning to handle missing values, inconsistencies and outliers
- Ensured data quality and integrity throughout the pipeline

### 2. Exploratory Data Analysis (EDA)
- Analysed distributions, correlations and trends across match variables
- Identified patterns in batting, bowling and match outcome data
- Visualised key performance indicators to guide feature selection

### 3. Feature Engineering
- Engineered relevant features from raw match statistics
- Selected variables most predictive of match outcomes using statistical techniques

### 4. Predictive Modelling
- Applied supervised learning models including regression and classification algorithms
- Evaluated model performance using cross-validation, accuracy, precision and recall metrics
- Tuned hyperparameters to optimise predictive accuracy

### 5. Analytical Reporting
- Produced visualisation-rich reports highlighting key performance trends
- Summarised findings and model outputs to support evidence-based decisions

---

## Key Findings

- Identified the top variables influencing England Men's T20 match outcomes
- Achieved strong predictive accuracy on held-out test data
- Highlighted actionable performance trends across batting and bowling metrics

---

## Model Output Charts

![Distribution of Performance Indicators](fig1_distributions.png)

![Boxplot Comparison](fig2_boxplots.png)

![Correlation Matrix](fig3_correlation.png)

![Logistic Regression Confusion Matrix](fig4_lr_confusion.png)

![Random Forest Feature Importance](fig5_rf_importance.png)

![Random Forest Confusion Matrix](fig6_rf_confusion.png)

![ROC Curve Comparison](fig7_roc_curve.png)

![Model Accuracy Comparison](fig8_accuracy_comparison.png)

---

## Repository Structure

```
t20-cricket-predictive-analytics/
│
├── data/                   # Raw and processed datasets
├── notebooks/              # Jupyter notebooks (EDA, modelling)
├── src/                    # Python scripts
│   ├── preprocessing.py
│   ├── eda.py
│   └── model.py
├── outputs/                # Reports, charts and visualisations
├── requirements.txt        # Python dependencies
└── README.md
```

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/larsen-analyst/t20-cricket-predictive-analytics.git

# Install dependencies
pip install -r requirements.txt

# Run the analysis
jupyter notebook notebooks/
```

---

## Skills Demonstrated

`Python` `Pandas` `NumPy` `Scikit-learn` `Predictive Modelling` `Supervised Learning` `Feature Engineering` `Exploratory Data Analysis` `Data Cleaning` `Data Visualisation` `Statistical Analysis`

---

## Author

**Larsen Peter Anandh**  
MSc Student – Performance Analysis and Applied Data Analytics, University of Essex  
[LinkedIn](https://www.linkedin.com/in/analystlarsen) | [GitHub](https://github.com/larsen-analyst)

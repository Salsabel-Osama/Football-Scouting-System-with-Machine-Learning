# ⚽ AI Football Scouting System

Machine Learning pipeline for player performance classification and market value prediction.

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge\&logo=python)

![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge\&logo=scikitlearn)

![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?style=for-the-badge\&logo=pandas)

![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue?style=for-the-badge\&logo=numpy)

![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

### Understanding what makes football players valuable using Machine Learning

</div>

---

# 📌 Project Overview

Football player valuation is one of the most challenging tasks in modern sports analytics.

This project explores FIFA player data to answer two important questions:

✅ What factors influence a player's market value?

✅ Can we predict player performance using statistics and player attributes?

The project combines:

* Data Analysis
* Feature Engineering
* Regression Models
* Classification Models
* Regularization Techniques
* Model Evaluation

to transform raw football data into actionable insights.

---

# 🎯 Objectives

### Regression Task

Predict a player's market value using player attributes and statistics.

### Classification Task

Classify players into performance categories:

* Low Performance
* Mid Performance
* High Performance
* Elite Performance

---

# 📊 Dataset

The dataset contains information about football players including:

| Feature           | Description         |
| ----------------- | ------------------- |
| Age               | Player age          |
| Position          | Playing position    |
| Country           | Nationality         |
| Team              | Current team        |
| Overall Rating    | Current rating      |
| Future Potential  | Potential rating    |
| Total Stats Score | Combined statistics |
| Market Value      | Target variable     |

---

# 🛠️ Feature Engineering

One of the most important parts of this project was creating meaningful features.

### 🌍 Country → Continent Conversion

Instead of using dozens of country names directly, countries were mapped to continents.

Benefits:

* Lower dimensionality
* Better generalization
* Reduced noise

---

### ⚽ Team Type Detection

Teams were automatically classified into:

* National Teams
* Club Teams

This added meaningful football context to the dataset.

---

### 📈 Log Transformation

The market value distribution was highly skewed.

A logarithmic transformation was applied to improve regression performance.

---

# 🔍 Exploratory Data Analysis


## Outliers before handeling



```text
figures/correlation_heatmap.png
```

![Outliers](figures/Outliers.png)

---

## Correlation Heatmap



```text
figures/correlation_heatmap.png
```

![Heatmap](figures/correlation_heatmap.png)

---

## Player Rating by Position



```text
figures/position_analysis.png
```

![Position Analysis](figures/position_analysis.png)

---

# 🤖 Machine Learning Models

## Regression Models

* Linear Regression
* Polynomial Regression
* Ridge Regression
* Lasso Regression

---

## Classification Models

* Logistic Regression
* Gaussian Naive Bayes
* Bernoulli Naive Bayes
* Complement Naive Bayes

---

# 📈 Model Performance

## Polynomial Regression

The best regression performance was achieved using Polynomial Regression.

📍 Add performance graph

```text
figures/polynomial_performance.png
```

![Polynomial](figures/polynomial_performance.png)

---

## Ridge 

📍 Add comparison graph

```text
figures/ridge_lasso_comparison.png
```

![Regularization](figures/ridge.png)

---

## Logistic Regression Confusion Matrix

📍 Add confusion matrix

```text
figures/confusion_matrix.png
```

![Confusion Matrix](figures/confusion_matrix.png)

---

# 🏆 Key Findings

### Market Value Prediction

* Polynomial Regression achieved the strongest predictive performance.
* Log transformation significantly improved accuracy.
* Regularization reduced overfitting.

### Performance Classification

* Logistic Regression achieved strong classification results.
* Most classification errors occurred between neighboring performance tiers.
* L2 Regularization outperformed L1 Regularization.

### Engineering Insights

The biggest improvement came from:

* Better feature engineering
* Data preprocessing
* Proper feature selection

rather than simply switching between models.

---

# 📂 Project Structure

```bash
FIFA-Player-Analytics-ML
│
├── data/
│   └── Fifa.csv
│
├── notebooks/
│   └── FIFA_Player_Analytics.ipynb
│
├── figures/
│   ├── correlation_heatmap.png
│   ├── confusion_matrix.png
│   ├── polynomial_performance.png
│   ├── player_value_distribution.png
│   └── position_analysis.png
│
├── README.md
│
└── requirements.txt
```

---

# 🚀 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* PyCountry
* Jupyter Notebook

---

# 🔮 Future Improvements

* Deploy the model as a web application
* Add more player statistics
* Experiment with XGBoost and Random Forest
* Create an interactive dashboard

---

# 👩‍💻 Author

**Salsabel Osama**

Computer Science Student

Interested in:

* Machine Learning
* Data Science
* Data Engineering
* AI Applications

---



  🚗 Car Price Prediction in the US Market

   📌 Problem Statement
A Chinese automobile company plans to enter the US market by setting up local manufacturing.  
To compete with US and European brands, they need to understand which factors influence car prices in the American market.  

The consulting firm collected a dataset of cars sold in the US.  
Your task: Model car prices using regression algorithms to identify significant variables and explain pricing dynamics.

---

   🎯 Business Goal
- Predict car prices based on independent variables.
- Identify the most important features affecting price.
- Provide insights for management to adjust design, strategy, and positioning.
- Build a recruiter-ready ML pipeline showcasing preprocessing, modeling, evaluation, and tuning.
---

    🛠️ Steps Implemented

    1. Loading & Preprocessing 
- Loaded dataset with `pandas`.
- Dropped identifiers (`car_ID`).
- Extracted brand from `CarName`.
- Handled missing values (median for numeric, mode for categorical).
- One-hot encoded categorical variables.
- Scaled numeric features for models sensitive to scale (Linear Regression, SVR).

    2. Model Implementation
Implemented five regression algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Support Vector Regressor (SVR)

    3. Model Evaluation 
Compared models using:
- R² Score (explained variance)
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)  
Residual plots checked for bias and variance.

    4. Feature Importance Analysis 
- Extracted feature importances from tree-based models.
- Used   Permutation Importance for model-agnostic ranking.
- Key drivers: `enginesize`, `horsepower`, `curbweight`, `carwidth`, `wheelbase`, `brand`.

    5. Hyperparameter Tuning 
- Tuned Random Forest, Gradient Boosting, and SVR using `GridSearchCV`.
- Improved generalization and reduced error.

---

   📊 Results

    🔎 Model Comparison (Tuned Versions)

| Model                   | R² Train | R² Test | MSE (Test)   | MAE (Test)   |
|--------------------------|----------|---------|--------------|--------------|
| GradientBoosting_Tuned   | 0.998162 | 0.932197 | 5.35e+06     | 1755.97      |
| RandomForest_Tuned       | 0.984235 | 0.904411 | 7.55e+06     | 1658.00      |
| SVR_Tuned                | 0.125495 | 0.102735 | 7.08e+07     | 4598.21      |

    ✅ Best Model
- Gradient Boosting Regressor (Tuned) achieved the highest test R² (0.93) and balanced error metrics.
- Random Forest Regressor (Tuned)** also performed well but slightly lower generalization.
-   SVR   underperformed significantly, showing poor fit for this dataset.

---
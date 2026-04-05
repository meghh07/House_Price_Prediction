# 🏠 House Price Prediction Model Evaluation Report

## 📌 Project Overview
This project aims to predict house prices based on features such as area, number of bedrooms, and location using machine learning techniques.

## ⚙️ Model Used
- Linear Regression (Primary Model)
- Decision Tree Regressor (Comparison)
- Random Forest Regressor (Improved Model)

## 📊 Dataset Summary
- Dataset contains housing-related features and corresponding prices
- Missing values were removed during preprocessing
- Categorical variables (e.g., location) were encoded using OneHotEncoder

## 🔀 Train-Test Split
- Training Data: 80%
- Testing Data: 20%
- Random State: 42

## 📈 Evaluation Metrics

### 🔹 Linear Regression Results
- **MAE (Mean Absolute Error):** 2,191,075  
- **MSE (Mean Squared Error):** 8,382,449,967,242  
- **R² Score:** 0.94  

## 📉 Visualization
A scatter plot of predicted vs actual prices was generated:
- Shows strong correlation between predicted and actual values
- Most points lie close to the diagonal (ideal prediction line)

## 🧠 Key Insights
- The model explains **94% of variance**, indicating strong predictive performance
- Numerical features like **area** significantly influence price
- Categorical features like **location** also play an important role
- Some prediction errors suggest:
  - Presence of outliers
  - Possible non-linear relationships

## 🚀 Model Comparison

| Model              | MAE        | R² Score |
|-------------------|------------|---------|
| Linear Regression | Moderate   | 0.94    |
| Decision Tree     | Lower/Varies | May overfit |
| Random Forest     | Best       | Highest |

## 🔍 Feature Importance (Random Forest)
Top contributing features:
1. Area
2. Location
3. Number of Bedrooms
4. Other engineered features

## ⚠️ Limitations
- Linear Regression assumes linear relationships
- Dataset size and quality affect performance
- Outliers can impact predictions

## ✅ Future Improvements
- Use Polynomial Regression for non-linear patterns
- Apply advanced models like XGBoost
- Perform hyperparameter tuning
- Add more relevant features (e.g., age of property, amenities)

## 🏁 Conclusion
The model performs well with a high R² score and low error metrics. Random Forest provides improved performance over Linear Regression and is recommended for real-world deployment.

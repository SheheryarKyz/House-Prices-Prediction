# House Price Prediction

## Objective

Build a machine learning model that predicts house prices using property features such as area, bedrooms, bathrooms, floors, location, and property condition.

---

## Dataset

House Price Prediction Dataset (Kaggle)

- 2,000 records
- 10 columns
- No missing values

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn

---

## Machine Learning Model

- Linear Regression

---

## Data Preprocessing

- Removed the `Id` column
- Applied One-Hot Encoding to categorical features:
  - Location
  - Condition
  - Garage
- Split the data into training and testing sets

---

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## Key Findings

- The model successfully learned relationships between property features and house prices.
- Visual comparisons between actual and predicted values provide insight into the model's predictive performance.
- This project demonstrates a complete regression workflow, from preprocessing to evaluation.

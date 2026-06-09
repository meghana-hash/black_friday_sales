# Black Friday Sales Prediction

## Project Description

Black Friday Sales Prediction is a machine learning project that predicts customer purchase amounts during Black Friday sales.

The model learns customer and product information patterns to estimate future purchase values. This helps businesses understand customer behaviour and improve sales planning.

---

## Objective

The objective of this project is to build a machine learning regression model that predicts the purchase amount based on customer details and product information.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn

---

## Dataset

The dataset contains customer shopping records from Black Friday sales.

### Features:

- User_ID
- Product_ID
- Gender
- Age
- Occupation
- City_Category
- Stay_In_Current_City_Years
- Marital_Status
- Product_Category_1
- Product_Category_2
- Product_Category_3

### Target:

- Purchase

The target represents the amount spent by the customer.

---

## Machine Learning Algorithm

### Random Forest Regressor

Random Forest Regression is used to predict continuous values by combining multiple decision trees and improving prediction accuracy.

---

## Project Workflow

1. Load the Black Friday sales dataset
2. Handle missing values
3. Convert categorical data into numerical format
4. Split data into training and testing sets
5. Train Random Forest Regression model
6. Predict purchase values
7. Evaluate model performance

---

## Model Performance

Evaluation Metric:

Mean Absolute Error (MAE)

Result:
2115.70

---

## Conclusion

The project successfully predicts customer purchase amounts using machine learning techniques.

The model can help businesses analyze customer behaviour and improve sales strategies.
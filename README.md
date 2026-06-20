# Zillow Home Value (Zestimate) Prediction using Machine Learning

## Project Overview

This project focuses on predicting Zillow home values (Zestimates) using Machine Learning regression models. The dataset was cleaned, preprocessed, and analyzed to identify important patterns affecting house prices. Multiple regression algorithms were trained and evaluated to determine the best-performing model.

## Objectives

* Perform data cleaning and preprocessing.
* Handle missing values and outliers.
* Analyze feature correlations.
* Apply feature scaling.
* Train multiple regression models.
* Compare model performance using Mean Absolute Error (MAE).
* Select the best model for home value prediction.

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn

## Machine Learning Models

* Linear Regression
* Lasso Regression
* Ridge Regression
* Random Forest Regressor

## Workflow

1. Loaded the Zillow dataset.
2. Removed irrelevant and highly missing columns.
3. Handled missing values using mean and mode imputation.
4. Performed Exploratory Data Analysis (EDA).
5. Detected and removed outliers.
6. Applied Label Encoding to categorical features.
7. Analyzed feature correlations using a heatmap.
8. Removed highly correlated features.
9. Split the data into training and validation sets.
10. Standardized the features using StandardScaler.
11. Trained multiple regression models.
12. Compared model performance using Mean Absolute Error (MAE).

## Model Performance

| Model                   | Validation MAE |
| ----------------------- | -------------- |
| Linear Regression       | 0.061687       |
| Lasso Regression        | 0.061684       |
| Ridge Regression        | 0.061687       |
| Random Forest Regressor | 0.065639       |

### Best Model

**Lasso Regression** achieved the lowest validation error and demonstrated the best performance on unseen data.

## Results

The project successfully predicted Zillow home values using machine learning techniques. Lasso Regression provided the most accurate predictions among the evaluated models.

## Project Structure

```text
Zillow_Home_Value_Prediction/
│
├── zillow_home_value_prediction.ipynb
├── Zillow.csv
├── README.md
└── screenshots/
```

## Conclusion

This project demonstrates a complete machine learning workflow for a regression problem, including data preprocessing, feature engineering, visualization, model training, and performance evaluation. The approach can be extended to real-world real estate valuation systems and predictive analytics applications.

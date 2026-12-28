# Level 2 Task 1: Predicting House Prices with Linear Regression

**Name:** Osunrinade Abiade Kehinde
**Internship:** Oasis Infobyte (OIBSIP) - Data Analytics

## Objective
Build a Linear Regression model to predict house prices based on property features and evaluate performance.

## Dataset
House Price Prediction Dataset (2,000 rows, 10 columns): Area, Bedrooms, Bathrooms, Floors, YearBuilt, Location, Condition, Garage, and Price.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Approach
1. Exploratory Data Analysis: checked missing values, duplicates, distributions, and correlations
2. Preprocessing: dropped Id, one-hot encoded Location, Condition, and Garage
3. Split data into 80% training and 20% testing sets
4. Trained Linear Regression model
5. Evaluated using MSE, RMSE, and R²

## Results
- RMSE: 279,859.73
- R² Score: -0.0067

The low R² shows the features have little linear relationship with Price in this dataset, suggesting prices were randomly generated.

## Files
- house_price_prediction.ipynb
- house_price_dataset.csv
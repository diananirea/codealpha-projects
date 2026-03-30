# Used Car Selling Price Prediction

## Project Overview
This project aims to predict the selling price of used cars based on various features such as present price, driven kilometers, fuel type,
selling type, transmission, owner count, and car age. The dataset contains information about used cars, which is processed through 
data cleaning, feature engineering, and machine learning model training.

## Dataset
The dataset used is `car data.csv`, which includes information on:
- `Car_Name`: Name of the car
- `Year`: Manufacturing year
- `Selling_Price`: Selling price of the car (target variable)
- `Present_Price`: Present showroom price
- `Driven_kms`: Kilometers driven
- `Fuel_Type`: Fuel type of the car
- `Selling_type`: Type of seller (Dealer or Individual)
- `Transmission`: Transmission type (Manual or Automatic)
- `Owner`: Number of previous owners

## Data Preprocessing Steps
1.  **Standardizing Text Columns**: Car names, fuel types, selling types, and transmission types were standardized (e.g., uppercase for car names, title case for others) and stripped of whitespace.
2.  **Handling Missing Values**: Missing `Selling_Price` and `Present_Price` values were filled with 0.00 (though initial inspection showed no missing values).
3.  **Deduplication**: Exact duplicate rows based on `Car_Name`, `Year`, and `Driven_kms` were removed.
4.  **Feature Engineering**: A new feature `Car_Age` was created by calculating the difference between the current year and the car's manufacturing year. The original `Year` column was then dropped.
5.  **One-Hot Encoding**: Categorical features (`Fuel_Type`, `Selling_type`, `Transmission`) were converted into numerical format using one-hot encoding.
6.  **Data Splitting**: The data was split into training (80%) and testing (20%) sets to prepare for model training and evaluation.

## Exploratory Data Analysis (EDA)
-   Descriptive statistics for `Selling_Price` and `Present_Price` were analyzed.
-   Distributions of `Year`, `Car_Name` (for cars with more than 5 entries), and `Fuel_Type` were visualized.

## Model Training and Evaluation
Two regression models were trained and evaluated:

### 1. Linear Regression
-   **R-squared (R2)**: 0.84
-   **Mean Absolute Error (MAE)**: 1.45
-   **Mean Squared Error (MSE)**: 7.08

### 2. Random Forest Regressor
-   **R-squared (R2)**: 0.78
-   **Mean Absolute Error (MAE)**: 0.98
-   **Mean Squared Error (MSE)**: 9.63

**Note**: While the Linear Regression model showed a higher R-squared, the Random Forest Regressor achieved a lower Mean Absolute Error,
suggesting it might be better at predicting the exact selling price for certain cases despite a slightly lower overall variance explanation. 
Further hyperparameter tuning could optimize both models.

## Visualizations
-   Quantity Distribution for `Year` (histogram)
-   `Car_Name` Distribution (count plot for top cars)
-   `Fuel_Type` Distribution (count plot)
-   Actual vs. Predicted Selling Prices (scatter plot for Linear Regression)


```bash
pip install pandas numpy scipy matplotlib seaborn scikit-learn

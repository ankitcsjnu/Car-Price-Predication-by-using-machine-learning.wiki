Welcome to the Car-Price-Predication-by-using-machine-learning 



 #Overview
This project aims to predict the price of used cars based on various features such as the car’s brand, model year, kilometers driven, fuel type, seller type, and more. By applying machine learning techniques, we build a regression model that can accurately estimate car prices, helping buyers and sellers make informed decisions.

 #Dataset:-
We used multiple versions of a car dataset sourced from CarDekho containing detailed attributes of used cars sold in India.

#Key features include:

name – Car name/model
year – Manufacturing year
selling_price – Price at which the car is being sold (target variable)
km_driven – Total kilometers driven
fuel – Type of fuel (Petrol/Diesel/CNG/LPG/Electric)
seller_type – Type of seller (Dealer/Individual/Trustmark Dealer)
transmission – Type of transmission (Manual/Automatic)
owner – Number of previous owners
mileage, engine, max_power, torque, etc. (based on dataset version)

 ML Models Used:-
We trained and evaluated the following machine learning regression models:
Linear Regression
Lasso Regression
Decision Tree Regressor
Random Forest Regressor

The models were compared using evaluation metrics such as R² Score, MAE, MSE, and RMSE.

#Tech Stack:--

Python
Pandas – for data manipulation
Matplotlib / Seaborn – for data visualization
Scikit-Learn – for preprocessing and modeling
Jupyter Notebook – for analysis and prototyping

Exploratory Data Analysis (EDA)

Visualized distributions of numerical features
Handled missing values and outliers
Performed encoding for categorical variables
Feature correlation analysis and selection

# Results:--

The best-performing model was Random Forest Regressor, achieving an R² Score of over 90% on the test data.

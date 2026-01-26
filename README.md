## 🏠 California House Price Predictor

This project predicts median house values in California using machine learning regression models.
It leverages Random Forest, Ridge Regression, and Support Vector Regression (SVR) to analyze real-world housing data, evaluate model performance, and fine-tune predictions.

## 📌 Project Overview

The project uses the california_housing_test_1.csv dataset to:

Explore housing features such as longitude, latitude, population, and income.

Visualize price trends by location.

Train multiple regression models to predict median house prices.

Compare model performance using R² score.

Tune the best-performing model for improved accuracy.

## 📊 Dataset

Source: California Housing Dataset (test split).
Key features:

longitude, latitude

housing_median_age

total_rooms, total_bedrooms

population, households

median_income

Target: median_house_value

⚙️ Technologies Used

Python (pandas, numpy, matplotlib, seaborn)

Scikit-learn (RandomForestRegressor, Ridge, SVR, train_test_split, metrics)

Matplotlib / Seaborn for data visualization

## 📈 Workflow

Data Loading & Cleaning

Load CSV file

Drop unnecessary columns

Handle missing values

Exploratory Data Analysis (EDA)

Histograms of features

Scatter plots of prices vs. location

Model Training

Train RandomForestRegressor, Ridge, and SVR

Compare performance using R² score

Hyperparameter Tuning

Tune n_estimators for Random Forest

Evaluate improvement

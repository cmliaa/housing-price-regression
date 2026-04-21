## House Price Prediction
This project builds a machine learning model to predict house prices using the Ames Housing dataset.
It includes data preprocessing, feature engineering, model training, evaluation, and hyperparameters tuning with RandomizedSearchCV.
## Dataset
This dataset contains numeric and catagorical features describing property characteristics. 
Target variable is SalePrice.
Data preprocessing is handled using scikit‑learn tools, including:

- Automatic detection of numeric vs categorical columns
- Imputation of missing values
- One‑hot encoding for categorical features
- Integration into a unified preprocessing pipeline

## Feature Engineering
Several additional features are created to improve predictive performance, including:
- Total SF (total square footage)
- House Age (age of the house at sale)
## Model
A scikit‑learn pipeline is used with:

- Median imputation for numeric features
- Most frequent imputation and one‑hot encoding for categorical features
- RandomForestRegressor as the final model

## Results
Model performance on the test dataset:
- R²: 0.9088
